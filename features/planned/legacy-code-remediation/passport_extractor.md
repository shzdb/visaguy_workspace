# Legacy review issues: `passport_extractor`

Part of [FEAT-007 legacy code remediation](README.md). Review date 17 November 2026; evidence is static source review (**source-wired**) unless a line says otherwise.

Health **B** · 15 issues: 3 high, 7 medium, 5 low.

## Summary

Reusable Frappe app that reads passport images/PDFs with PaddleOCR, parses the TD3 MRZ (with check-digit correction, MRZ recovery and a printed-text fallback) and stores the result on a 'Passport Extraction' record with a review/verify workflow. OCR runs in background jobs on a dedicated 'passport_extraction' RQ queue, either in-process ('Built-in') or by POSTing the file to a separate FastAPI 'passport reading service' (service/) protected by bearer keys. The code is unusually disciplined about PII in logs and error messages (stable error codes, redacted messages, record names only), lazy-loads heavy OCR libraries, and has a large test suite. The main risks are in data correctness (MRZ expiry-date century logic), trust boundaries (any private File can be fed to the Administrator-run OCR job), resource limits on untrusted PDFs, unbounded automatic re-runs, and a broad, flat permission model over highly sensitive PII with indefinite retention.

Surface: 4 whitelisted endpoints (api.verify_extraction, api.retry_extraction, extraction_queue.requeue_pending_extractions, extraction_queue.retry_failed_extractions; the latter two are System Manager only); 1 scheduler job (cron */10 jobs.rerun_service_unavailable); after_install/after_migrate hooks write common_site_config; 0 doc_events, 0 permission hooks, 0 patches; 2 DocTypes (Passport Extraction, Passport Extractor Settings) + 1 Role; ~261 Frappe test functions + 27 service tests; ~7.7k Python lines incl. tests.

## Strengths

- Consistent PII hygiene in logs and errors: stable error codes, redacted user messages, only record names in log lines; the service logs only extension and size, never file names or content.
- Heavy OCR/CV imports are lazy, so web workers never load PaddleOCR; OCR runs on a dedicated queue with an explicit 1800 s timeout and a fallback to 'long'.
- Passport files are required to be private (validate_passport_file) and the verify note records changed field labels, never values.
- Controller-enforced status state machine, immutable request/verification audit fields, and enqueue_after_commit for every job.
- Service side: constant-time multi-key bearer auth, bounded upload copy with temp-file cleanup in finally, single OCR slot per worker with 503 + Retry-After, fully pinned requirements.lock, systemd unit with PrivateTmp/NoNewPrivileges.
- Bulk admin tools default to dry_run and are guarded with frappe.only_for('System Manager').
- Extensive tests for MRZ parsing, recovery, queueing, backends, review actions and the service.

## Issues

Status values: `open`, `in-progress`, `fixed` (with commit), `wont-fix` (with reason).

| ID | Severity | Category | Issue | Effort | Status |
|---|---|---|---|---|---|
| PEX-001 | High | correctness | Expired passports get an expiry date 100 years in the future (MRZ century logic) | S | open |
| PEX-002 | High | security | Any private File can be referenced and OCR'd as Administrator, leaking its text to the requester | M | open |
| PEX-003 | High | performance | Untrusted PDFs are rendered with no page-count or page-size limit and all pages are held in memory | M | open |
| PEX-004 | Medium | correctness | Automatic re-run of SERVICE_UNAVAILABLE failures has no attempt cap and can loop indefinitely | M | open |
| PEX-005 | Medium | correctness | Records stuck in Processing/Queued after a worker crash are never recovered automatically | M | open |
| PEX-006 | Medium | security | Flat permission model over passport PII: one role reads, edits and deletes every record | M | open |
| PEX-007 | Medium | data-integrity | Pipeline and audit fields are editable in the form, so the verify workflow can be bypassed | S | open |
| PEX-008 | Medium | security | Passport PII retained indefinitely and duplicated into Version history and retry copies | M | open |
| PEX-009 | Medium | correctness | Impossible date of birth in an MRZ candidate raises ValueError and aborts the whole file | S | open |
| PEX-010 | Medium | config-hygiene | Passport files and the service API key may be sent over plain HTTP | S | open |
| PEX-011 | Low | maintainability | Unexpected extraction errors are swallowed with no exception type or traceback | S | open |
| PEX-012 | Low | maintainability | Dead in-place retry path and contradictory retry limits | S | open |
| PEX-013 | Low | data-integrity | verify_extraction clears any review field the caller omits | S | open |
| PEX-014 | Low | config-hygiene | Dependency and config hygiene: heavy OCR libs forced on the bench, loose ranges, dev deps in prod lock, inconsistent limits | S | open |
| PEX-015 | Low | config-hygiene | Install/migrate hook rewrites bench-wide common_site_config and prints; legacy temp PNG can leak | S | open |

## Details

### PEX-001: Expired passports get an expiry date 100 years in the future (MRZ century logic)

- **Severity:** High · **Category:** correctness · **Effort:** S · **Status:** open
- **Location:** passport_extractor/passport_extractor/passport_extractor/ocr/mrz_parser.py:139-143
- **Evidence:** if is_expiry:
    if yy < current_yy: century = 2100
- **Impact:** Any passport whose expiry year is earlier than the current year (e.g. expired in 2025, parsed in 2026) is stored as expiring in 2125. Such a record can classify as 'Extracted' with all check digits valid, the form's 'This passport has expired' banner (passport_extraction.js:39-43) never shows, and downstream visa logic that trusts expiry_date treats an expired passport as valid. No test covers an expired passport.
- **Fix:** Use a sliding window for expiry (e.g. treat yy as 20yy unless that is more than ~20 years in the future, then 19yy/20yy accordingly; never jump to 2100 for a past year). Add tests for passports expired last year, expiring this year, and 10 years out; consider flagging expired passports for review.

### PEX-002: Any private File can be referenced and OCR'd as Administrator, leaking its text to the requester

- **Severity:** High · **Category:** security · **Effort:** M · **Status:** open
- **Location:** passport_extractor/passport_extractor/passport_extractor/utils.py:77-110, passport_extractor/passport_extractor/passport_extractor/doctype/passport_extraction/passport_extraction.py:67-69, passport_extractor/passport_extractor/passport_extractor/jobs.py:33-34
- **Evidence:** if not file_doc.is_private: raise ... (only existence + privacy checked)
frappe.set_user("Administrator")
- **Impact:** validate_passport_file only checks that the File exists and is private; it never checks that the creating user may read that File or that it is attached to this record. Frappe v15 core does not validate Attach-field URLs either. A user with create on Passport Extraction (role 'Passport Extractor User', or any caller of the REST API) can point passport_file at another doctype's private attachment (HR documents, other applicants' scans); the worker reads it as Administrator and stores the OCR output in raw_ocr_text / raw_extraction_result, which the same role can read (permlevel 1 granted). This is an IDOR that exposes private file contents.
- **Fix:** On insert/update of passport_file, require that the File is attached to this Passport Extraction or to its source_doctype/source_document, or that frappe.has_permission('File', 'read', file_doc, user=requested_by) is true; reject changes to passport_file after the record leaves Queued. Keep the Administrator elevation in the job but validate ownership before enqueueing.

### PEX-003: Untrusted PDFs are rendered with no page-count or page-size limit and all pages are held in memory

- **Severity:** High · **Category:** performance · **Effort:** M · **Status:** open
- **Location:** passport_extractor/passport_extractor/passport_extractor/ocr/pdf_renderer.py:29-48, passport_extractor/passport_extractor/passport_extractor/core/analysis.py:113-119, passport_extractor/passport_extractor/passport_extractor/core/analysis.py:176-179
- **Evidence:** for page in pdf_document:
    pix = page.get_pixmap(matrix=matrix, alpha=False)
- **Impact:** Every page of the PDF is rasterised at 200 DPI into a list before any OCR, and Image.frombytes bypasses Pillow's decompression-bomb guard. A small (under-limit) PDF with hundreds of pages or a huge MediaBox yields gigabytes of pixmaps; uploads come from FileFlo guest submissions. When nothing is found at the capped size, _search_page re-runs every variant at full resolution, multiplying passes (up to ~16 OCR passes per page across all pages). Effects: worker OOM/SIGKILL (leaving the record stuck, see PEX-005), 1800 s queue timeouts, and service workers (same code) being exhausted.
- **Fix:** Render lazily page by page and stop at a small MAX_PAGES (a passport needs 1-2 pages); reject pages whose pixel area exceeds a cap (check page.rect before get_pixmap) and set a max pixel budget for the full-resolution fallback; consider Image.MAX_IMAGE_PIXELS explicitly for images. Return a stable error code (e.g. FILE_TOO_LARGE) when limits are exceeded.

### PEX-004: Automatic re-run of SERVICE_UNAVAILABLE failures has no attempt cap and can loop indefinitely

- **Severity:** Medium · **Category:** correctness · **Effort:** M · **Status:** open
- **Location:** passport_extractor/passport_extractor/passport_extractor/jobs.py:68-128, passport_extractor/passport_extractor/passport_extractor/backends.py:150-152, passport_extractor/passport_extractor/passport_extractor/api.py:87-98
- **Evidence:** except requests.ReadTimeout: ... raise ServiceUnavailable(SERVICE_UNAVAILABLE)
"modified": [">", add_days(now_datetime(), -RERUN_WINDOW_DAYS)]
- **Impact:** A read timeout is classified as SERVICE_UNAVAILABLE, and the 10-minute scheduler re-creates a new Passport Extraction for every such failure while /readyz is OK. Each retry is a brand-new record (retry_count always 0), so the controller's MAX_RETRY_COUNT never applies, and the 7-day window is measured on the newest record's modified time, so it never expires. A file that consistently takes longer than request_timeout (default 1000 s; the slowest pilot file took ~560 s) produces an endless chain of records, each tying up a service worker for up to 1000 s plus 210 s of retry sleeps.
- **Fix:** Count prior attempts per source/file (e.g. a retry_of link or counting siblings with the same source) and stop after N; distinguish read timeouts (SERVICE_TIMEOUT, not auto-rerun) from connection failures/503; anchor the window on the original failure's creation. Add a test for a chain of repeated failures.

### PEX-005: Records stuck in Processing/Queued after a worker crash are never recovered automatically

- **Severity:** Medium · **Category:** correctness · **Effort:** M · **Status:** open
- **Location:** passport_extractor/passport_extractor/passport_extractor/jobs.py:22-65, passport_extractor/passport_extractor/passport_extractor/extraction_queue.py:104-158, passport_extractor/passport_extractor/hooks.py (scheduler_events)
- **Evidence:** frappe.only_for("System Manager")  # requeue_pending_extractions
"*/10 * * * *": ["...jobs.rerun_service_unavailable"]
- **Impact:** OCR uses 1-2 GB per job; an OOM kill, deploy, or Redis flush terminates the job without running the except/finally path, leaving the record in Processing (or Queued with a lost job) forever. The only recovery is the manual, System-Manager-only requeue_pending_extractions action; the scheduler only handles SERVICE_UNAVAILABLE failures. Applicants' passports silently never get extracted until someone notices.
- **Fix:** Add a scheduled sweep that finds Processing records older than the queue timeout (processing_started_on + 1800 s) and Queued records with no live job, and either requeues them (bounded) or marks them Failed with a stable code; alert when the count is non-zero.

### PEX-006: Flat permission model over passport PII: one role reads, edits and deletes every record

- **Severity:** Medium · **Category:** security · **Effort:** M · **Status:** open
- **Location:** passport_extractor/passport_extractor/passport_extractor/doctype/passport_extraction/passport_extraction.json (permissions), passport_extractor/passport_extractor/hooks.py:122-128 (permission hooks commented out), passport_extractor/passport_extractor/passport_extractor/api.py:65-70
- **Evidence:** {'role': 'Passport Extractor User', 'read': 1, 'write': 1, 'create': 1, 'delete': 1}
{'permlevel': 1, 'role': 'Passport Extractor User', 'read': 1, 'write': 1}
- **Impact:** There are no permission_query_conditions/has_permission hooks and no if_owner/user-permission scoping, so every holder of 'Passport Extractor User' sees every applicant's passport number, DOB, names, MRZ lines and raw OCR text across all sources. permlevel 1 is granted to the same role, so it protects nothing. The role can also delete Verified records (no on_trash guard), destroying the verification audit trail. retry_extraction checks only doctype-level create, not read on the failed record.
- **Fix:** Scope access by source document (has_permission/permission_query_conditions delegating to the source_doctype/source_document permission), split a reviewer role from a viewer role, reserve permlevel 1 (raw OCR/MRZ) for a narrower role, remove delete from the user role or block deleting Verified/Superseded records, and check read permission on the specific record in retry_extraction.

### PEX-007: Pipeline and audit fields are editable in the form, so the verify workflow can be bypassed

- **Severity:** Medium · **Category:** data-integrity · **Effort:** S · **Status:** open
- **Location:** passport_extractor/passport_extractor/passport_extractor/doctype/passport_extraction/passport_extraction.json (fields status, mrz_valid, *_check_valid, confidence, requires_review, retry_count, last_job_id, error_code, passport_file), passport_extractor/passport_extractor/passport_extractor/utils.py:41-51, passport_extractor/passport_extractor/passport_extractor/api.py:40-62
- **Evidence:** 'fieldname': 'status', 'fieldtype': 'Select', ... 'reqd': 1   (not read_only)
"Needs Review": {"Verified", "Rejected", "Duplicate"}
- **Impact:** Because status is a normal editable Select and Needs Review/Extracted -> Verified are allowed controller transitions, any user with write can mark a record Verified by a plain form save or REST PUT, skipping verify_extraction's required-field check and verification note. mrz_valid, check-digit flags, confidence, retry_count and last_job_id can also be hand-edited, and passport_file can be swapped after extraction so the stored values no longer correspond to the file.
- **Fix:** Mark machine-produced fields read_only (and set_only_once for passport_file); in the controller, reject a transition to Verified unless it comes from verify_extraction (e.g. a flag set by the API) and reject edits to engine-produced fields outside the job context.

### PEX-008: Passport PII retained indefinitely and duplicated into Version history and retry copies

- **Severity:** Medium · **Category:** security · **Effort:** M · **Status:** open
- **Location:** passport_extractor/passport_extractor/passport_extractor/doctype/passport_extraction/passport_extraction.json (track_changes: 1; raw_ocr_text, raw_extraction_result, mrz_line_1/2), passport_extractor/passport_extractor/passport_extractor/services/extraction_service.py:150-163
- **Evidence:** doc.raw_ocr_text = json.dumps(result["raw_ocr_lines"])
track_changes 1
- **Impact:** Every OCR line of the data page, both MRZ lines and the parsed values are stored with no retention or purge job; each retry creates another full copy. track_changes writes old/new values (passport numbers, DOB, raw OCR JSON) into tabVersion, and Frappe's docinfo (frappe/desk/form/load.py get_versions) returns Version data to anyone who can read the record without permlevel filtering, so permlevel 1 is not a real boundary. Deleting a record still leaves Version and Deleted Document copies. This conflicts with data-minimisation obligations for passport data.
- **Fix:** Define a retention policy: purge or null raw_ocr_text/raw_extraction_result/MRZ lines after verification or N days via a scheduled job, delete superseded/failed duplicates and their Versions, and disable track_changes (or exclude PII fields) in favour of a value-free audit comment.

### PEX-009: Impossible date of birth in an MRZ candidate raises ValueError and aborts the whole file

- **Severity:** Medium · **Category:** correctness · **Effort:** S · **Status:** open
- **Location:** passport_extractor/passport_extractor/passport_extractor/ocr/mrz_parser.py:144-152, passport_extractor/passport_extractor/passport_extractor/core/analysis.py:127-135
- **Evidence:** candidate = date(2000 + yy, mm, dd)   # outside the try
except Exception: return _build_result(started, OCR_ENGINE_ERROR, ...)
- **Impact:** For the date of birth, date(2000 + yy, mm, dd) is evaluated before the try/except, so a candidate whose DOB passes the check digit but has an invalid month/day (likely with OCR noise, and made more likely by _correct_field searching substitutions until the check digit matches, and by MRZ recovery) raises ValueError. The exception escapes _search_scale, and analyse_file returns OCR_ENGINE_ERROR for the whole file, discarding valid candidates from other variants/pages.
- **Fix:** Move the candidate construction inside the try (return None on ValueError) and add tests for invalid-date strings with valid check digits (e.g. month 13, day 00).

### PEX-010: Passport files and the service API key may be sent over plain HTTP

- **Severity:** Medium · **Category:** config-hygiene · **Effort:** S · **Status:** open
- **Location:** passport_extractor/passport_extractor/passport_extractor/doctype/passport_extractor_settings/passport_extractor_settings.py:13-15, passport_extractor/passport_extractor/passport_extractor/backends.py:143-149
- **Evidence:** if not url.startswith(("http://", "https://")):
headers={"Authorization": f"Bearer {api_key}"}
- **Impact:** Settings validation explicitly accepts http:// service URLs, and the backend POSTs the full passport image plus the bearer key. Unless the service is on the same host (default bind is 127.0.0.1), a misconfiguration sends PII and credentials in cleartext over the network.
- **Fix:** Require https:// unless the host is loopback (or an explicit 'allow insecure' flag is set), and document TLS termination for remote service deployments.

### PEX-011: Unexpected extraction errors are swallowed with no exception type or traceback

- **Severity:** Low · **Category:** maintainability · **Effort:** S · **Status:** open
- **Location:** passport_extractor/passport_extractor/passport_extractor/jobs.py:52-63, passport_extractor/passport_extractor/passport_extractor/services/extraction_service.py:100-102, passport_extractor/passport_extractor/passport_extractor/core/analysis.py:134-135
- **Evidence:** except Exception:
    frappe.logger().error("Unhandled worker error during passport extraction")
- **Impact:** To avoid PII, broad excepts log a fixed string only, with no exception class, module or line. Production failures (library upgrades, OOM-adjacent errors, the ValueError in PEX-009) are recorded as generic OCR_ENGINE_ERROR and cannot be diagnosed without reproducing them.
- **Fix:** Log the exception class and a stack trace with frame locations only (traceback.format_tb without exception args) or use a redacting log_error helper; keep message text out.

### PEX-012: Dead in-place retry path and contradictory retry limits

- **Severity:** Low · **Category:** maintainability · **Effort:** S · **Status:** open
- **Location:** passport_extractor/passport_extractor/passport_extractor/services/extraction_service.py:105-121, passport_extractor/passport_extractor/passport_extractor/utils.py:24-25, passport_extractor/passport_extractor/passport_extractor/doctype/passport_extraction/passport_extraction.py:76-90
- **Evidence:** MAX_RETRY_COUNT = 3
EXTRACTION_RETRY_LIMIT = 2
- **Impact:** services.extraction_service.retry_extraction (Failed -> Queued in place with retry_count) is only used by tests; production retries (api.create_retry_extraction, bulk retry, scheduler, the_visaguy desk) all create new records, so retry_count/limits never apply. Two different limits (3 and 2) and a dead state transition mislead maintainers into thinking retries are bounded (see PEX-004).
- **Fix:** Remove the in-place retry path and retry_count enforcement, or make it the single retry mechanism; keep one limit constant and enforce it in create_retry_extraction.

### PEX-013: verify_extraction clears any review field the caller omits

- **Severity:** Low · **Category:** data-integrity · **Effort:** S · **Status:** open
- **Location:** passport_extractor/passport_extractor/passport_extractor/api.py:109-123, passport_extractor/passport_extractor/passport_extractor/api.py:144-151
- **Evidence:** for fieldname in REVIEW_FIELD_LABELS:
    value = parsed.get(fieldname)
- **Impact:** All six review fields are always written; a whitelisted-API caller (or another app) that sends only passport_number and date_of_birth silently sets surname, given names, nationality and expiry to None on a Verified record. The desk dialog sends all fields, so the risk is in programmatic callers.
- **Fix:** Only apply keys present in the payload (distinguish missing from explicitly empty), or require the full set and reject partial payloads.

### PEX-014: Dependency and config hygiene: heavy OCR libs forced on the bench, loose ranges, dev deps in prod lock, inconsistent limits

- **Severity:** Low · **Category:** config-hygiene · **Effort:** S · **Status:** open
- **Location:** passport_extractor/pyproject.toml:10-15, passport_extractor/service/requirements.lock (pytest, iniconfig, pluggy), passport_extractor/service/passport_service/config.py:26,45, passport_extractor/passport_extractor/passport_extractor/core/constants.py:3
- **Evidence:** "PyMuPDF>=1.24.0", "Pillow>=10.0.0",
pytest==9.2.0
- **Impact:** The Frappe app installs paddleocr/paddlepaddle (GB-scale) into every bench even when the Service backend is used, and PyMuPDF/Pillow have no upper bound, so a bench update can pull an untested major (and Pillow may conflict with Frappe's own pin). The service production lock includes test tooling. Upload limits disagree: Settings default 15 MB vs from_env default 25 MB, Frappe fallback 10 MB.
- **Fix:** Move OCR libraries to an optional extra used only by Built-in mode, add upper bounds for PyMuPDF/Pillow, split requirements-dev.lock from the prod lock, and use one documented upload limit.

### PEX-015: Install/migrate hook rewrites bench-wide common_site_config and prints; legacy temp PNG can leak

- **Severity:** Low · **Category:** config-hygiene · **Effort:** S · **Status:** open
- **Location:** passport_extractor/passport_extractor/passport_extractor/extraction_queue.py:31-61, passport_extractor/passport_extractor/passport_extractor/ocr/paddle_ocr_engine.py:132-146
- **Evidence:** update_site_config("workers", workers, validate=False, site_config_path=config_path)
with tempfile.NamedTemporaryFile(suffix=".png", delete=False) as tmp: image.save(...)
- **Impact:** A per-site migrate silently changes worker configuration for every site on the bench and uses print() for operator messaging. In the legacy (in_memory=False) OCR path, a failure in image.save leaves a passport-derived PNG in the system temp dir because the unlink is only in the later try/finally.
- **Fix:** Document the queue as a deployment step (or log via frappe.logger) instead of mutating common config on migrate; wrap the temp-file creation and save in the same try/finally that unlinks it.

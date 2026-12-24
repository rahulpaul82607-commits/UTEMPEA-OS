UTEMPEA OS — B2B Medical Verification & AI Guardrail REST API
Deterministic, Zero-LLM, Zero-PHI verification infrastructure for Medical AI/LLM pipelines, Hospital P&T Committees, Biopharma Medical Affairs, and Biomedical Researchers.
🔗 Live Portal & Interactive Demo (No Login): https://utempea.vercel.app/
⚡ Live B2B REST API Endpoint: GET / POST https://utempea.vercel.app/api/citation-check
🧪 1-Click Live JSON Proof (Retracted 1998 Lancet Study): Run Live API Call ↗
Why UTEMPEA Exists
Google organizes information. LLMs generate fluent text. UTEMPEA validates primary biomedical provenance.
Generic medical LLMs and RAG pipelines routinely hallucinate DOIs, cite retracted papers, or present animal-only / preprint studies as clinical evidence. Asking another probabilistic LLM to grade its own citations does not solve hallucination risk.
UTEMPEA provides an independent, zero-LLM deterministic verification layer that queries primary biomedical registries directly in real time, flags retractions and integrity caveats, returns an explicit "unavailable" status when upstream registries fail (never guessing), and signs every verdict with a canonical SHA-256 provenance receipt.
What Is Live Today vs. Roadmap (Transparent Status)
Module Status Capabilities
B2B Citation, Retraction & Hallucination REST API 🟢 Live Now.
Live GET/POST /api/citation-check querying CrossRef REST API, PubMed (NCBI E-Utilities), and OpenAlex for DOIs, PMIDs, PubMed URLs, and full paper titles. Detects retractions, Expressions of Concern, hallucinated/non-existent IDs, preprints, and preclinical caveats with SHA-256 receipts.
Zero-PHI Client-Side PDF & Batch AI Scanner 🟢 Live Now.
Browser-local PDF parsing (PDF.js), hyperlink extraction, and automatic local browser OCR (Tesseract.js) for scanned/image PDFs—zero files or PHI ever hit our servers. Audits up to 20 unique DOIs/PMIDs per scan, auto-detects NCTxxxxxxxx clinical trial IDs, and exports a Master SHA-256 HTML bibliography report.
3-Layer Structured Claim Pre-Audit 🟢 Live Now.
Foundational structural screening for unpublished manuscripts, clinical protocol summaries, and non-diagnostic patient notes (Researcher, Doctor, and Patient layers).
ClinicalTrials.gov Primary Outcome Endpoint-Change Audit (NCT) 🟡 In Active Build (Milestone 1).
Standalone deterministic Python module comparing ClinicalTrials.gov API v2 current records against dated Record History v1 snapshots across a 10-trial Phase 3 validation benchmark (added, removed, materially changed, and unchanged controls + "unavailable" edge-case handling).
3+1 Human Specialist Sign-Off & Enterprise Bulk/MCP APIs ⚪ Pilot / Roadmap.
Async <72h vetted specialist review webhooks (Stage 1), batch REST / MCP server wrappers for AI agent loops, and institutional hospital/biopharma integrations.
Quickstart: Live B2B REST API (/api/citation-check)
Endpoint
GET  https://utempea.vercel.app/api/citation-check?query=<DOI_OR_PMID_OR_TITLE>
POST https://utempea.vercel.app/api/citation-check
1. Quick Test with cURL
   curl -X POST "https://utempea.vercel.app/api/citation-check" \
  -H "Content-Type: application/json" \
  -d '{"query": "10.1016/S0140-6736(97)11096-0"}'
2. Drop-In Python Guardrail (for Clinical RAG / Medical AI Agents)
   import requests

def verify_citation(query: str) -> dict:
    """Verify a DOI, PMID, PubMed URL, or paper title deterministically via UTEMPEA."""
    resp = requests.post(
        "https://utempea.vercel.app/api/citation-check",
        json={"query": query},
        timeout=12,
    )
    resp.raise_for_status()
    return resp.json()

# Example 1: Retracted 1998 Lancet paper -> RED (CRITICAL_RETRACTED)
result = verify_citation("10.1016/S0140-6736(97)11096-0")
print(result["verdict"], "|", result["retractionStatus"], "|", result["provenance"]["traceId"])

# Example 2: Hallucinated / Non-existent DOI -> RED (HALLUCINATED_OR_NOT_FOUND)
fake = verify_citation("10.1056/NEJMoa9999999")
print(fake["verdict"], "|", fake["riskFlag"])

# Example 3: Verified NEJM Phase 3 RCT (KEYNOTE-189) -> GREEN (NOT_RETRACTED)
valid = verify_citation("10.1056/NEJMoa1801005")
print(valid["verdict"], "|", valid["evidenceTier"])
3. Representative Live JSON Response
{
  "ok": true,
  "comparisonStatus": "available",
  "checkedAt": "2026-12-24T10:00:00.000Z",
  "query": {
    "type": "DOI",
    "value": "10.1016/S0140-6736(97)11096-0",
    "raw": "10.1016/S0140-6736(97)11096-0"
  },
  "verdict": "RED",
  "verdictLabel": "RED LIGHT: RETRACTED PUBLICATION DETECTED",
  "riskFlag": "CRITICAL_RETRACTED",
  "retractionStatus": "RETRACTED",
  "citationExists": true,
  "evidenceTier": "Peer-Reviewed Publication",
  "sourcesQueried": ["CrossRef", "OpenAlex", "PubMed"],
  "record": {
    "title": "RETRACTED: Ileal-lymphoid-nodular hyperplasia, non-specific colitis, and pervasive developmental disorder in children",
    "journal": "Lancet",
    "year": "1998",
    "doi": "10.1016/s0140-6736(97)11096-0",
    "pmid": "9500320"
  },
  "provenance": {
    "traceId": "UTMP-CIT-XXXXXXXX",
    "sha256": "<64-char-canonical-sha256-digest>"
  }
}
4. Instant Browser API Tests
🔴 Retracted Publication (Lancet 1998): Test Live JSON ↗
🔴 Fake / AI-Hallucinated DOI: Test Live JSON ↗
🟢 Verified Phase 3 RCT (KEYNOTE-189, NEJM): Test Live JSON ↗
✅ API Health Check: Check Status ↗
Core Architecture & Privacy Guarantees
1. Zero-LLM Verification Logic: All verdicts (GREEN, YELLOW, RED, or unavailable) are computed strictly from deterministic primary-registry metadata, Crossmark/PubMed publication-type flags, OpenAlex retraction flags, and strict title-similarity thresholds.
2. Fail-Safe "unavailable" Behavior: If upstream primary registries are unreachable or time out, UTEMPEA returns HTTP 503 with "comparisonStatus": "unavailable" rather than fabricating a verdict.
3. True Zero-PHI Document Scanning: PDF text parsing, link extraction, and OCR run 100% locally inside the client browser. Unpublished manuscripts, pharma decks, and clinical notes are never uploaded to UTEMPEA servers—only public bibliographic identifiers (DOI, PMID) hit public registries.
4. Canonical SHA-256 Provenance Receipts: Every single-citation and batch-bibliography audit generates a canonical SHA-256 digest and exportable HTML audit certificate for institutional compliance trails.
Target B2B Use Cases
Medical AI & Clinical RAG Teams: Plug /api/citation-check into LLM agent loops to block hallucinated DOIs and retracted studies before responses reach clinicians or researchers.
Hospital P&T Committees & Clinical Informatics: Zero-PHI literature verification and evidence-hierarchy checks without storing patient data.
Biopharma Medical Affairs & Medical Writing: Rapid client-side PDF bibliography audits for dossiers, slide decks, and scientific communications.
Academic Supervisors & Independent Researchers: Pre-submission manuscript and thesis reference screening.
B2B API Pilots & Contact
Interested in a free sandbox API pilot, bulk batch/MCP endpoints for your medical AI stack, or sharing candid technical/clinical feedback?
Live Portal & API: https://utempea.vercel.app/
Founder: Rahul Paul (rahulpaul82607@gmail.com)
Regulatory & Informational Disclaimer
UTEMPEA OS is a bibliographic verification, research auditing, and structured clinical information API/platform. It is not a diagnostic medical device, does not provide medical advice, and does not replace licensed clinical judgment or formal regulatory review.

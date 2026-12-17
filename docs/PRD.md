# Butterfly AI — Product Requirements Document

Version: 1.0
Status: Initial Planning

## 1. Product Overview

Butterfly AI is an AI Research & Evidence Analysis Platform.

It helps users discover, analyze, compare, verify, and synthesize
information from authorized sources into evidence-based answers
and structured research reports.

Tagline:
Research smarter. Understand deeper. Trust the evidence.

## 2. Product Vision

Turn scattered information into structured, traceable evidence
and reliable research insights.

Butterfly AI is a specialized research product, not a general-purpose
AI assistant intended to replace ChatGPT, Gemini, or Claude.

## 3. Target Users

- Students
- Researchers
- Teachers and educators
- Professionals and knowledge workers

Initial product focus:
Students, researchers, and knowledge workers.

## 4. Core Product Principles

- Evidence-grounded answers
- Traceable sources and citations
- User-controlled source selection
- Transparent research activity
- Honest handling of insufficient evidence
- Privacy and security by design
- Human review before final report export

Core evidence chain:

Source -> Evidence -> Claim -> Conclusion

## 5. Research Modes

### 5.1 Quick Research

- Understand the user's research question.
- Retrieve relevant authorized sources.
- Generate a concise grounded answer.
- Display supporting evidence and citations.
- Avoid unnecessary multi-agent execution.

### 5.2 Deep Research

- Create a research plan.
- Retrieve information from multiple authorized sources.
- Extract and organize evidence.
- Compare supporting and conflicting information.
- Check claims against available evidence.
- Generate a structured research report.
- Evaluate answer quality and citation support.

## 6. Source Selection

Users must control which sources the AI can use.

Supported source modes:

- My Resources: selected uploaded documents and saved resources.
- Specific Websites: URLs explicitly provided by the user.
- Search the Internet: external search when authorized.
- All Sources: combine the sources explicitly authorized by the user.

The system must not silently switch source modes or bypass restrictions.

## 7. Unified Research Inputs

The research workspace should support one unified conversation containing:

- Text questions
- PDF and document uploads
- Spreadsheet and presentation uploads
- Image uploads and image understanding
- Website URLs
- Pasted text
- Voice input through speech-to-text
- Internet search when authorized

All inputs in a research session should preserve source identity and provenance.

## 8. Core Features

### MVP

- User authentication
- Research projects and sessions
- Unified text-based research conversation
- PDF, DOCX, TXT, MD, CSV, XLSX, PPTX, PNG, JPG, and WebP ingestion
- Basic OCR for supported scanned documents
- User-controlled source selection
- Quick Research
- RAG ingestion and retrieval
- Evidence and citation display
- Deep Research workflow foundation
- Basic Planner, Researcher, Analyst, Fact-Checker, and Writer agents
- Research report generation
- PDF and DOCX export
- Voice input through speech-to-text
- Responsive web interface

### Later Enhancements

- Advanced chart and table understanding
- Audio and video ingestion
- Advanced academic citation formats
- Voice output and real-time voice interaction
- Advanced research collaboration
- More sophisticated evaluation and analytics

File extensions must only be advertised as supported after their parsing and validation pipelines have been implemented and tested.

## 9. Evidence and Citation Requirements

Every important factual claim in a research report should be linked
to its supporting evidence when available.

Evidence records should preserve:

- Source ID
- Document or website identity
- Page number or location when available
- Supporting text or extracted content
- Related claim
- Evidence relationship
- Verification status

The system must:

- Never fabricate citations.
- Distinguish supporting and conflicting evidence.
- Report insufficient evidence when appropriate.
- Preserve source provenance.
- Allow users to review results before export.

## 10. Report and Export Features

Report sections may include:

- Title
- Executive Summary
- Research Question
- Methodology
- Findings
- Evidence Analysis
- Discussion
- Conclusion
- References

MVP exports:
PDF and DOCX.

Future exports:
CSV, XLSX, PPTX, BibTeX, RIS, and ZIP.

## 11. Non-Functional Requirements

- Secure authentication and authorization
- User data isolation
- Reliable document processing
- Maintainable modular architecture
- Responsive interface
- Error handling and logging
- AI evaluation and testing
- Cost and usage monitoring
- Scalable background processing when required

## 12. MVP Success Criteria

The MVP should allow a user to:

1. Register and sign in.
2. Create a research project.
3. Upload supported documents.
4. Select authorized sources.
5. Ask questions in a research conversation.
6. Receive answers grounded in retrieved evidence.
7. Inspect supporting citations.
8. Run a basic Deep Research workflow.
9. Generate and review a research report.
10. Export the report as PDF or DOCX.

## 13. Product Boundaries

Butterfly AI is a research and evidence analysis platform.

It does not guarantee that every external source is accurate.
It must communicate uncertainty and evidence limitations.

The platform must respect website access rules, copyright,
user permissions, and applicable privacy requirements.

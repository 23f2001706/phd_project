# Privacy Impact Assessment Algorithm - Detailed Summary

## Overview
A hybrid RAG-based (Retrieval Augmented Generation) system that combines pattern matching, image detection, and LLM-powered contextual analysis to detect personal data in documents and assess GDPR compliance requirements.

---

## Algorithm Pipeline

### **Stage 1: Document Ingestion & Extraction**
- Upload PDF document via Flask web interface
- Extract text content using PyPDF2 library (page-by-page extraction)
- Scan PDF structure for embedded XObject images
- Filter images by size (≥80x80 pixels) to identify potential photographs vs icons/logos
- Categorize images as profile_photo, large_photo, small_photo, or icon based on dimensions

---

### **Stage 2: Text Preprocessing & Chunking**
- Clean and normalize extracted text
- Split text into overlapping chunks using RecursiveCharacterTextSplitter approach
  - Chunk size: 1000 characters
  - Overlap: 200 characters
- Overlapping ensures no personal data is missed at chunk boundaries
- Chunks prepared for both pattern matching and LLM analysis

---

### **Stage 3: Multi-Layer Personal Data Detection**

#### **Layer 1: Regex Pattern Matching**
- Apply strict regular expressions for structured data:
  - **Email**: `\b[A-Za-z0-9._%+-]+@[A-Za-z0-9.-]+\.[A-Z|a-z]{2,}\b`
  - **Phone**: `(?:\+91[\s-]?)?[6-9]\d{9}` (Indian format)
  - **Date of Birth**: `\b(?:0?[1-9]|[12][0-9]|3[01])[/-](?:0?[1-9]|1[0-2])[/-](?:19|20)\d{2}\b`
  - **IP Address**: `\b(?:(?:25[0-5]|2[0-4][0-9]|[01]?[0-9][0-9]?)\.){3}...\b`
  - **National ID**: PAN, Aadhar patterns
- Validate matches using custom validators (e.g., phone must have 10+ digits)

#### **Layer 2: Embedded Image Detection**
- Detect actual photographs embedded in PDF (not text mentions)
- Extract image metadata: dimensions, page number, size category
- Flag as Photo/Image personal data if profile-sized images found

#### **Layer 3: LLM-Powered Contextual Analysis (RAG)**
- Pass text chunks to Google Gemini Pro LLM with structured prompt
- Prompt instructs LLM to:
  - Identify unstructured PII (names, addresses, gender)
  - Distinguish between actual personal data vs technical/project mentions
  - Return findings in structured format: `FOUND: Type | Value | Context`
- Parse LLM response and extract detected attributes

---

### **Stage 4: False Positive Filtering**
- Apply context-aware exclusion rules to eliminate false positives:
  - **Photo/Image**: Filter "image processing", "computer vision", "GAN pipeline"
  - **Health Information**: Filter "patient folders" (medical AI projects), "biomarker detection"
  - **Biometric Data**: Filter "retinal imaging project", "face detection model"
  - **Race/Ethnicity**: Filter "DeepRacer", "race competition"
  - **Date of Birth**: Filter "age estimation model", "age classification"
  - **Address**: Filter "memory address", "IP address", "MAC address"
- Check if evidence contains technical indicators (project, model, pipeline, algorithm, etc.)
- Only retain genuinely personal data

---

### **Stage 5: Risk Score Calculation**
- Assign predefined weights to each data type (1-10 scale):
  - **Weight 10 (Critical)**: National ID, Financial Info, Health Info, Biometric Data
  - **Weight 9 (High)**: Address, Race/Ethnicity, Religious Beliefs, Political Opinion
  - **Weight 8 (Moderate-High)**: Phone, Photo, Date of Birth
  - **Weight 7 (Moderate)**: Name, Email
  - **Weight 5-6 (Low)**: Gender, IP Address

- **Document-Type Aware Scoring**:
  - Detect if document is Resume/CV (contains: experience, education, skills)
  - For resumes: Apply reduced multiplier (0.6x) since standard fields are expected
  - For sensitive documents: Full scoring with sensitivity bonuses

- **Formula**:
  ```
  Base Score = Σ(attribute weights) / number of attributes
  Sensitivity Bonus = min(sensitive_count × 1.0, 3)
  Final Score = min(Base Score + Sensitivity Bonus, 10)
  ```

---

### **Stage 6: Risk Level Classification**
- Map numerical score to categorical risk level:
  - **8-10**: CRITICAL (Red)
  - **6-7.99**: HIGH (Orange)
  - **4-5.99**: MEDIUM (Yellow)
  - **2-3.99**: LOW (Teal)
  - **0-1.99**: MINIMAL (Green)

---

### **Stage 7: Assessment Recommendation**
- Based on risk level and detected sensitive categories:
  - **DPIA Required**: CRITICAL risk OR (HIGH risk + 2+ sensitive data types)
  - **Enhanced PIA Recommended**: MEDIUM or HIGH risk
  - **Basic PIA Sufficient**: LOW or MINIMAL risk (typical for resumes)

---

### **Stage 8: Detailed Analysis Generation**
- Pass detection results back to Gemini LLM
- Generate comprehensive GDPR compliance report including:
  - Executive Summary
  - Detailed Findings Table
  - Applicable GDPR Articles (Art. 6, 9, 32, 35)
  - Immediate Actions & Long-term Recommendations
  - Technical & Organizational Safeguards
- Convert Markdown response to HTML using Python markdown library with extensions (tables, fenced_code, nl2br)

---

### **Stage 9: Response & Presentation**
- Return JSON response containing:
  - Document statistics (text length, chunks, pages, images)
  - Detected attributes with evidence
  - Risk assessment (score, level)
  - Recommendation (DPIA/Enhanced PIA/Basic PIA)
  - Formatted HTML analysis report
- Display results in responsive web UI with:
  - Visual risk score gauge
  - Color-coded risk level badges
  - Attribute cards with evidence
  - Printable detailed report

---

## Technical Stack
- **Backend**: Flask (Python)
- **PDF Processing**: PyPDF2
- **LLM**: Google Gemini Pro
- **Markdown Rendering**: Python markdown library
- **Frontend**: HTML/CSS/JavaScript (Vanilla)

---

## Key Differentiators
1. **Context-Aware**: Doesn't just keyword match - understands context (project work vs actual PII)
2. **Multi-Modal**: Detects both text-based PII and embedded images
3. **Document-Aware**: Adjusts scoring based on document type (resume vs sensitive docs)
4. **Hybrid Approach**: Combines deterministic regex with probabilistic LLM for accuracy
5. **GDPR-Aligned**: Recommendations directly mapped to GDPR articles and requirements

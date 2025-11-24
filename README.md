# **Student Document Portal — IDOR Vulnerability & Secure Fix**

This project demonstrates a complete **Build → Break → Fix** security workflow by intentionally building an **insecure Student Document Portal**, exploiting its **IDOR (Insecure Direct Object Reference)** vulnerabilities, and then implementing a fully secure version following OWASP best practices.

---

# **Project Overview**

The Student Document Portal allows students to:

* Upload PDF documents
* View their uploads
* Download their files

The initial version contained **intentional security flaws** to allow:

* Penetration testing
* IDOR exploitation
* Demonstrating secure remediation

The final version implements:

* JWT authentication
* Server-controlled identity
* Authorization enforcement
* UUID document IDs
* Secure upload validation
* Logging & rate limiting
* Full defense-in-depth

---

#  **Running the Project**

## **Frontend Setup (React Vite)**

1. Install dependencies:

```bash
npm install
```

2. Fix React TypeScript errors:

```bash
npm install --save-dev @types/react @types/react-dom
```

3. Start the dev server:

```bash
npm run dev
```

4. To run inside Burp Suite’s embedded browser:

```bash
npm run dev -- --host 0.0.0.0
```

---

## **Backend Setup (Flask)**

1. Install Python dependencies:

```bash
pip install -r requirements.txt
```

2. Run the backend:

```bash
python app.py
```

*(In my system)*

```bash
C:\Python314\python.exe app.py
```

Backend runs at:
👉 **[http://127.0.0.1:5000](http://127.0.0.1:5000)**

Frontend runs at:
👉 **[http://localhost:3000](http://localhost:3000)**

---

#  **PART 1 — The ROOT Cause of the IDOR in This App**

**IDOR = Insecure Direct Object Reference**
It happens when a user accesses protected resources simply by modifying object identifiers like:

* `user_id`
* `file_id`
* `doc_id`

The vulnerable version intentionally contained **two major IDOR flaws** (and one minor flaw).

---

##  **VULNERABILITY #1 — User chooses ANY `user_id` (List endpoint)**

**File:** `app.py` → `/api/documents`

```python
@app.route("/api/documents", methods=["GET"])
@auth_required
def list_documents():
    user_id = request.args.get("user_id")

    # vulnerable: user sends any user_id and sees their files
    docs = Document.query.filter_by(user_id=user_id).all()

    return jsonify([serialize_document(d) for d in docs])
```

###  Why this is vulnerable

* Backend **trusts** the `user_id` sent by the client
* Attacker edits request in Burp Suite:

```
GET /api/documents?user_id=2
```

###  Impact

Attacker retrieves **another student’s entire document list**
→ **Broken Access Control (IDOR)**

---

##  **VULNERABILITY #2 — Download ANY file by guessing `file_id`**

**File:** `app.py` → `/api/documents/download`

```python
doc_id = request.args.get("file_id", type=int)
doc = Document.query.get(doc_id)

# vulnerable: no check if the file belongs to logged user
return send_from_directory(app.config["UPLOAD_FOLDER"], doc.stored_name)
```

###  Why this is vulnerable

Document IDs were predictable: `1,2,3,4...`

Attacker can try:

```
/api/documents/download?file_id=1  
/api/documents/download?file_id=2  
/api/documents/download?file_id=3  
```

###  Impact

Attacker downloads **another student’s private PDF file**.

---

##  BONUS — Vulnerability #3 (Upload Impersonation)

```python
user_id = request.form.get("user_id")
```

Attacker uploads a document **as another user** simply by modifying `user_id`.

---

#  **PART 2 — Why These Bugs Are Intentional**

The project required:

✔ Build an insecure version
✔ Break it using Burp Suite
✔ Fix it using secure coding

Therefore, the vulnerable version included:

1. Predictable auto-increment document IDs
2. No authorization checks
3. Trusting user-controlled `user_id`
4. Blind acceptance of user-submitted values

---

#  **PART 3 — How the IDOR Happens in the React App**

**File:** `App.tsx`

```ts
fetch(`${API_BASE_URL}/api/documents?user_id=${userId}`)
```

###  Problem

The frontend sends `userId`, and:

👉 Backend trusts it
👉 Burp Suite can modify it
👉 IDOR occurs

---

#  **PART 4 — Summary of the Entire IDOR Attack Flow**

1. **Attacker logs in** (gets valid token)
2. **Modifies user_id or file_id** in Burp Suite
3. **Backend performs no verification**
4. **Attacker gets unauthorized data**

This is a textbook IDOR vulnerability.

---

#  **PART 5 — Vulnerable Functions Overview**

* `list_documents()` → IDOR #1
* `download_document()` → IDOR #2
* `upload_document()` → Minor IDOR #3

These functions trusted user inputs.

---

#  **PART 6 — How the Secure Version Fixes Everything**

Below is a summary of the secure version (full explanation included in your report).

---

##  **Fix 1 — JWT Authentication (Server Controls Identity)**

Identity comes from:

```python
payload = jwt.decode(token, SECRET)
g.current_user.id
```

NOT from user input.

---

##  **Fix 2 — Ownership Checks**

```python
if doc.user_id != g.current_user.id:
    return 403
```

Prevents unauthorized downloads.

---

##  **Fix 3 — UUID Document IDs**

```python
id = db.Column(db.String(36), primary_key=True)
```

Prevents ID enumeration.

---

##  **Fix 4 — Secure Uploads (No More user_id Field)**

```python
user_id=g.current_user.id
```

Impersonation impossible.

---

##  **Fix 5 — Frontend No Longer Sends user_id**

```ts
fetch("/api/documents", { headers: { Authorization: `Bearer ${token}` } })
```

Identity is fully backend-controlled.

---

##  **Fix 6 — Logging & Rate Limiting**

* Logs unauthorized actions
* Blocks IP after repeated failures
* Detects enumeration attacks

---

##  **Fix 7 — Strong PDF Validation (MIME + Magic Header)**

Rejects fake PDFs disguised as `.pdf`.

---

#  **FIXED VERSION — Summary**

The application now fully implements:

✔ JWT identity enforcement
✔ Secure authorization checks
✔ UUID IDs
✔ Input validation
✔ Logging
✔ Rate limiting
✔ Safe file handling
✔ No client-side identity parameters

IDOR is fully eliminated.

---

#  **Conclusion**

This project shows a complete real-world workflow:

* Building an intentionally vulnerable app
* Exploiting it using Burp Suite
* Fixing it using OWASP principles
* Validating that all vulnerabilities are eliminated

The final system follows best practices for API security, file upload safety, and secure access control.
Welcome to the ResumeGPT wiki!
<html>
<body>
<!--StartFragment--><html><head></head><body><p>Awesome — here's a <strong>GitHub README-style article</strong> you can use for your project homepage. It summarizes the <strong>technologies used</strong>, <strong>what you learned</strong>, and <strong>what users can expect</strong> from ResumeGPT. You can tweak it further, but this will make a great first impression on your repo.</p>
<hr>
<h1>📄 ResumeGPT – AI-Powered Resume Analyzer</h1>
<p><strong>ResumeGPT</strong> is a Django-based web application that lets users upload resumes (PDF or plain text) and receive AI-powered feedback on grammar, clarity, and relevance to a given job description — all thanks to OpenAI's GPT model.</p>
<h2>🚀 Features</h2>
<ul>
<li>
<p>✅ Upload your resume as a PDF or text file</p>
</li>
<li>
<p>🤖 Get instant analysis powered by OpenAI GPT</p>
</li>
<li>
<p>✍️ Feedback on grammar, clarity, and structure</p>
</li>
<li>
<p>🎯 Optional job description matching (job-fit analysis)</p>
</li>
<li>
<p>🛠️ API-first architecture (tested with Postman)</p>
</li>
<li>
<p>⚡ Ready for async task processing (Celery + Redis ready)</p>
</li>
<li>
<p>📤 Built with Django REST Framework for scalability</p>
</li>
</ul>
<hr>
<h2>🧠 What We did</h2>
<p>This project is more than just uploading files — it’s a complete learning journey through backend development, NLP, and cloud AI integration:</p>
<h3>💻 Backend Development</h3>
<ul>
<li>
<p>Django project structure &amp; configuration</p>
</li>
<li>
<p>File handling via Django and DRF</p>
</li>
<li>
<p>REST API development using class-based views</p>
</li>
</ul>
<h3>📄 PDF and Text Extraction</h3>
<ul>
<li>
<p>Reading and parsing PDF files using <strong>PyMuPDF</strong></p>
</li>
<li>
<p>Handling scanned resumes using OCR (optional extension)</p>
</li>
</ul>
<h3>🧠 AI/NLP Integration</h3>
<ul>
<li>
<p>OpenAI GPT-4 API for text analysis</p>
</li>
<li>
<p>Prompt engineering for job-fit evaluation</p>
</li>
</ul>
<h3>⚙️ Optional: Async Task Handling (Celery + Redis)</h3>
<ul>
<li>
<p>Preparing to run time-consuming tasks like AI analysis in the background</p>
</li>
<li>
<p>Setting up task queues for scalability</p>
</li>
</ul>
<hr>
<h2>🛠️ Technologies Used</h2>

Tool/Library | Purpose
-- | --
Django | Web framework & API development
Django REST Framework | For building RESTful API endpoints
PyMuPDF | Extracting text from PDF resumes
OpenAI API | To analyze text using GPT
python-dotenv | Securely store API keys
Celery + Redis (optional) | Async processing of large files
Postman | API testing & development

<p>Process documents using Python</p>
</li>
<li>
<p>Integrate GPT into web apps</p>
</li>
<li>
<p>Build and deploy REST APIs with Django</p>
</li>
</ul>
</li>
</ul>
<hr>
<h2>📦 How to Use (Local Setup)</h2>
<ol>
<li>
<p>Clone the repo</p>
<pre><code class="language-bash">git clone https://github.com/your-username/resumegpt.git
cd resumegpt
</code></pre>
</li>
<li>
<p>Create and activate a virtual environment</p>
<pre><code class="language-bash">python -m venv venv
.\venv\Scripts\activate  # on Windows
</code></pre>
</li>
<li>
<p>Install dependencies</p>
<pre><code class="language-bash">pip install -r requirements.txt
</code></pre>
</li>
<li>
<p>Add your OpenAI API key to a <code inline="">.env</code> file</p>
<pre><code>OPENAI_API_KEY=sk-xxxxxxxxxxxxxxxx
</code></pre>
</li>
<li>
<p>Run migrations and start the server</p>
<pre><code class="language-bash">python manage.py migrate
python manage.py runserver
</code></pre>
</li>
<li>
<p>Use Postman to <code inline="">POST</code> a resume PDF to <code inline="">/api/upload/</code></p>
</li>
</ol>
<hr>
<h2>🧩 Future Improvements</h2>
<ul>
<li>
<p>Resume scoring system (percentage or rating)</p>
</li>
<li>
<p>Support for multiple file formats (.docx)</p>
</li>
<li>
<p>Job-matching using vector embeddings</p>
</li>
<li>
<p>Frontend with React or Next.js</p>
</li>
<li>
<p>Deploy on Vercel/DigitalOcean with Docker</p>
</li>
</ul>
<hr>
</body>
</html>
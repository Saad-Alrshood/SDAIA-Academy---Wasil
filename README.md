Wasil – AI-Powered Public Transport Passenger Assistant

Project Overview

Wasil is a bilingual AI-powered passenger assistant developed as an educational project for the SDAIA Academy AE-203 course, Building AI Agent Systems.

The project simulates a digital customer service assistant for Darb Transit Authority, a fictional public transport authority. It helps passengers in both Arabic and English by answering trip-related questions, retrieving information from transport policies, and creating complaint tickets in a simulated environment.

Wasil is designed to handle passenger requests through a combination of language understanding, tool calling, and retrieval-augmented generation (RAG).

Problem Statement

Public transport inquiries may involve multiple tasks within a single message. For example, a passenger may ask about a delayed trip, whether they are eligible for a refund, and how to submit a complaint.

Handling such requests requires the assistant to:

Identify the relevant trip and verify its status.

Retrieve the applicable fare or refund policy.

Create a complaint ticket when requested and when sufficient information is available.

Ask for clarification or abstain when the available information is insufficient.

Wasil brings these tasks together into one assistant workflow.

Key Features

Bilingual Support: Understands and responds to passenger inquiries in Arabic and English.

Trip Status Lookup: Uses the get_trip_status tool to retrieve trip information.

Policy Information Retrieval: Uses RAG to search policy documents and provide answers supported by source references.

Complaint Registration: Uses the create_ticket tool to create simulated complaint tickets and return a ticket reference when successful.

Structured Information Extraction: Extracts relevant details such as route, date, complaint type, and refund requests.

Controlled Agent Execution: Applies a configurable maximum number of agent steps.

Abstention and Clarification: Requests missing information or declines to answer when evidence is insufficient.

Safety Controls: Tests handling of synthetic personal information, malicious instructions, and out-of-scope requests.

How It Works

Wasil follows a structured workflow:

Receives a passenger message in Arabic or English.

Identifies the passenger's intent and extracts relevant information.

Validates the extracted information before executing an action.

Calls the appropriate tool to check trip status or register a complaint.

Retrieves relevant policy passages when answering policy-related questions.

Generates a response based on verified tool results and retrieved documents.

Abstains or requests clarification when the available evidence is insufficient.

Technology and Concepts

Python

AI Agents and Tool Calling

Retrieval-Augmented Generation (RAG)

FastAPI

Structured Data Extraction and Validation

Agent Workflow Evaluation

Safety and Input/Output Validation

Git and GitHub

Google Colab

Evaluation and Testing

The project includes a reference evaluation set of at least 40 cases covering:

Passenger information extraction.

Tool execution and error handling.

Policy-based answers and source citations.

Abstention when sufficient evidence is unavailable.

Safety and input validation.

The evaluation process also examines agent execution limits, response quality, and the impact of configuration changes.

Project Scope and Limitations

Wasil is an educational prototype built using fully synthetic data for the fictional Darb Transit Authority.

The project operates in a simulated environment without requiring a live model provider API key. Trip information and complaint registration are simulated.

It does not process actual refunds, connect to real transport ticketing systems, or provide a production service to the public.

Further validation, integration with real data sources, security reviews, and operational approvals would be required before any real-world deployment.

Training Program

Developed as part of the SDAIA Academy AE-203 – Building AI Agent Systems training program.

References
https://github.com/SDAIAAcademy
https://github.com/SDAIAAcademy/ae-203
https://sdaiaacademy.github.io/ae-203
# واصل | Wasil

مساعد تجريبي لركاب هيئة درب الافتراضية. يستعلم عن حالة الرحلة، ويسجل التذكرة، ويجيب عن أسئلة السياسات مع إسناد أو امتناع. البيانات اصطناعية. الفريق: فريق واصل.
ضمن دورة «بناء أنظمة وكلاء الذكاء الاصطناعي»، بالاستناد إلى [أكاديمية سدايا](https://github.com/SDAIAAcademy) و[مقرر AE-203](https://github.com/SDAIAAcademy/ae-203/tree/ba00f32aa651c0ed76e0c929ca916b63806a404f).

## التشغيل من مجلد المشروع

استخدم Python 3.11 أو 3.12 أو 3.13 في بيئة افتراضية. شغّل الأوامر من المجلد الذي يحوي هذا الملف.

```bash
python -m pip install -r requirements.txt
python -m pytest -q verify_service.py
python student_service.py
```

افتح http://127.0.0.1:8000/docs . تعرض GET /health اسم الفريق ووضع التشغيل. تقبل POST /ask حقل text من 1 إلى 2000 حرف وتاريخ received اختياريًا بصيغة YYYY-MM-DD. يمكن تجربة «من أنت؟» أو “What is the daily fare cap for card payments?”. المدخل الفارغ أو التاريخ غير الصالح يعيد 422. تستخدم الخدمة المحاكي دون مفاتيح. تشغيل أول تثبيت يحتاج إلى الإنترنت. عند تعذّر تحميل أداة عد الرموز تستخدم المكتبة عدًا تقريبيًا.

## ملفات المشروع

- student_service.py: نقطة التشغيل وواجهتا HTTP وتطبيق إعدادات الفريق قبل استدعاء الوحدات المرجعية llm.py وdarb.py وwasil.py.
- project.json: التعريف المختار، التعليمات المختبرة، حد الخطوات 4، وعتبة الامتناع 6.0. ملفات data/ هي بيانات الهيئة الافتراضية.
- cases.json: الحالات المرجعية الأربعون وحالتا الفريق. evaluate.py يقيس الاستخراج مباشرة ويقيس الأدوات والإجابات على مساعد الفريق. للتحقق من واجهات HTTP نفسها شغّل verify_service.py.
- evidence/: تجارب الفريق في التقييم ومعايرة المقيّم والأمان، وفحوص الخدمة مع الاستجابات المسجلة.
- runs.jsonl: سجل تفصيلي لكل حالة مع النتيجة واللغة والفئة. أعد القياس بالأمر `python evaluate.py`؛ يستبدل سجل المقارنة بتشغيلين جديدين.

## نتائج التجربة

| التجربة | العتبة | الحالات الناجحة | الاستدعاءات | مثال تكلفة ألف طلب بالدولار (المعدّل المنخفض / المرتفع) |
|---|---:|---:|---:|---|
| إعدادات الفريق | 6.0 | 37/42 | 70 | 0.1084 / 3.4566 |
| مقارنة النشاط 4.1 | 4.0 | 36/42 | 76 | 0.1132 / 3.603 |

الأسعار الافتراضية من مختبر المقرر: 0.10/0.40 أو 3/15 دولارًا لكل مليون رمز إدخال/إخراج. طريقة العد في القياس الأول: tokenizer. النتائج تخص المحاكي. يظل الإعداد الذي اختاره الفريق في اليوم الثالث هو الإعداد الفعلي للخدمة.

عتبة المقارنة التي اختارها الفريق في 4.1 هي 4. إذا طابقت عتبة الخدمة، يتكرر القياس بالإعداد نفسه. لتجربة أثر تغيير العتبة، حدّث COMPARISON_THRESHOLD في نشاط 4.1 وأعد تنزيل ملفه ثم أعد بناء المشروع.

## الحالات التي تحتاج مراجعة

- GC-28 (grounded): expected P01.3 / not on buses; got Riders pay with a Darb card, a contactless bank card or the Darb app. [P01.3]
- GC-29 (grounded): expected P02.1 / 16; got The cap applies per card, not per person. [P02.1]
- GC-30 (grounded): expected P03.1 / 15 minutes; got A trip from end to end takes 20 minutes. [P32.3]
- GC-31 (grounded): expected P03.2 / 14; got The refund is credited to the same card or app within 5 working days. [P03.2]
- GC-34 (grounded): expected P03.1 / 25; got تسير الحافلات كل 15 دقيقة في الذروة وكل 30 دقيقة خارج الذروة. [P38.2]

قد يعيد الاسترجاع فقرة لا تجيب عن السؤال، وقد يكون معرّف المصدر صحيحًا مع اختيار الجملة الخطأ. الضوابط القائمة على الأنماط محدودة وقد تُخفي نصًا سليمًا. تسجيل التذاكر وإحالة الحالات محاكاة داخل الذاكرة وتبدأ من جديد عند إعادة التشغيل. الخدمة نموذج تعليمي للاستخدام المحلي.

## التسليم والإصدارات

انقل ملفات المشروع إلى مستودع فريقك، وأرفق دفاتر تطبيقك المحفوظة. حافظ على سجل التعديلات الفعلية، وسمِّ الإصدار النهائي v1.0. دوّن تفسيرك لحالة تعثرت، وقرارك بشأن تجربة العتبة، في نسخة README التي ستسلّمها.

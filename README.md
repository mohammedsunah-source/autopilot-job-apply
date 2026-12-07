<p align="center">
  <img src="assets/icon.png" width="160" alt="Autopilot Job Apply icon">
</p>

<h1 align="center">Autopilot Job Apply</h1>
<p align="center"><b>يبحث ويقدّم على الوظائف تلقائياً</b> — AI that searches for jobs in your field and applies for you, on autopilot.</p>

---

## ماذا تفعل المهارة؟

ترفع سيرتك الذاتية مرة واحدة وتوافق على نموذجين من الرسائل، ثم يعمل الذكاء الاصطناعي تلقائياً بشكل دوري من بريدك في Gmail دون أي تدخل منك:

1. **يحلل الـCV** ويستخرج تخصصك وخبرتك وشهاداتك والخدمات التي تستطيع تقديمها.
2. **يبحث** عن وظائف مفتوحة مناسبة، وشركات تعمل في مجالك، ومدراء ذوي اختصاص لهم إيميل منشور علناً.
3. **يكتب رسالة خاصة لكل شركة** — تقديم على وظيفة، أو عرض خدماتك مع السؤال عن الشواغر، أو تعريف بك للمدير المختص.
4. **يرفق الـCV بصيغة PDF** مع كل رسالة.
5. **لا يراسل نفس الشركة مرتين** — كل ما أُرسل يُحفظ بتصنيف في Gmail ويُفحص قبل كل إرسال.
6. **يقرأ الردود**: من رفض أو طلب التوقف يُضاف لقائمة الحظر، والردود الإيجابية تصلك في سجل التشغيل.

## What it does

Upload your CV once. On a schedule, the agent finds matching jobs, companies in your field and relevant hiring managers, writes one personalized email per company, attaches your CV as a PDF, and sends it from your Gmail — never contacting the same company twice.

## Safeguards

- Uses only email addresses published publicly by the company — never guessed.
- One company = one email, ever (across all tracks).
- Default 10 emails per run, Sunday–Thursday, sent automatically; switch to `"mode": "draft"` anytime if you prefer to review first.
- Never invents experience or facts; never replies on your behalf.
- Pause anytime by turning off the scheduled task or setting `"mode": "paused"`.

## Requirements

- Claude with skills enabled
- Gmail connector
- Web search
- Scheduled tasks (for recurring runs)

## Install

Download [`SKILL.md`](SKILL.md) (or the whole folder) and add it as a skill in Claude, then say:
**«قدّم على الوظائف بدلاً عني»** and attach your CV.

## Files

```
SKILL.md          the skill instructions
assets/icon.svg   icon (vector)
assets/icon.png   icon 512×512
```

---

Built by **Eng. Mohammed Sunah**.

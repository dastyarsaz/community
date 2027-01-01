# قرارداد منابع | Resource formats (draft)

هدف، استفاده مجدد بدون وابستگی به یک محیط اجرایی است. این راهنما نسخه مقدماتی است؛ قالب‌های اختصاصی هنوز قرارداد نهایی API یا Sync نیستند.

| نوع | فرمت پیشنهادی |
|---|---|
| Skill | استاندارد [Agent Skills](https://agentskills.io/specification): پوشه هم‌نام با `name` و `SKILL.md` |
| Knowledge | Markdown UTF-8، CSV، JSON/JSONL، PDF مجاز + فهرست منابع |
| Tool | OpenAPI یا توضیح API با عملیات و مجوزها |
| MCP | توصیف سرور و ارجاع به [MCP](https://modelcontextprotocol.io/) |
| Prompt | Markdown + اطلاعات کاربرد |
| Assistant | توصیف YAML/JSON و ارجاع به منابع؛ آداپتورهای اجرا جدا |
| Workflow | تعریف پلتفرم مربوط با نسخه و وابستگی |
| Evaluation | JSONL/YAML یا Markdown، ورودی/معیار/نسخه مورد آزمون |
| Article / News / Tutorial | Markdown با frontmatter، نویسنده، تاریخ و منابع |

## Metadata

از [قالب نمونه](../templates/resource/metadata.yaml) برای گفت‌وگو درباره قرارداد استفاده کنید. برای مهارت‌ها اطلاعات الزامی `name` و `description` در frontmatter خود SKILL.md می‌ماند؛ metadata اضافی Agent Skills از نوع رشته به رشته است. تعاریف نمایشی سایت و وضعیت انتشار را با دستورالعمل مهارت مخلوط نکنید.

- شناسه ثابت و یکتا را مستقل از مسیر و عنوان انسانی نگه دارید.
- مسیر Git و commit هنگام همگام‌سازی ثبت شوند؛ digest از محتوای واقعی محاسبه شود، نه حدس.
- مجوز، منشأ، انتساب، زبان و وابستگی مستند شوند.
- نسخه منبع، نسخه منتشرشده و نسخه نصب‌شده مفاهیم جدا هستند.
- منابع معنادار برای مدل را از metadata کاتالوگ و وضعیت مجوز جدا کنید.
- پوشه‌های templates و examples صرفاً آموزشی هستند و نباید خودکار به کاتالوگ وارد شوند.

## Portable skills

Write `SKILL.md` with YAML frontmatter and concise instructions, place longer material in `references/`, and use relative paths. Scripts and assets are optional. A portable file format does not guarantee tool availability, permission or equivalent runtime behavior.

## Portable knowledge

Keep the original authorized files and source references in Git. Embeddings, chunking outputs and indexes are derived runtime state and must be regenerated or imported through validated platform-specific mechanisms. Do not put private datasets or credentials in this public repository.

## Project documentation

For assistants and workflows, document the role, inputs, outputs, dependencies, and stable references. Keep platform-specific runtime settings separate. For tools, describe interfaces, permissions, inputs, outputs, and dependencies. Link portable skills to their upstream `SKILL.md` and keep its directory and skill name consistent. Give knowledge resources their provenance and reuse terms.

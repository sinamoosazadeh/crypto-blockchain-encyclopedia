# Crypto & Blockchain Encyclopedia

**A source-grounded, versioned, continuously audited encyclopedia of cryptography, blockchain systems, digital assets, and their security.**

دانشنامه‌ای پژوهشی و چندجلدی برای مطالعهٔ نظام‌مند تاریخ پول و پول دیجیتال، رمزنگاری، شبکه‌های توزیع‌شده، بلاک‌چین‌ها، دارایی‌های رمزنگاری‌شده، معماری پروتکل‌ها، زیرساخت انتقال و نگه‌داری، اقتصاد پروتکل و امنیت کلاسیک و پساکوانتومی.

- **Repository:** `sinamoosazadeh/crypto-blockchain-encyclopedia`
- **Default branch:** `main`
- **Primary language:** فارسی معیار، همراه با اصطلاحات canonical انگلیسی
- **Project status:** M0 — Foundation and continuity system
- **Current status source:** [WORK_STATE.md](00-project-control/WORK_STATE.md)

> این مخزن از صفر آغاز شده است. هیچ جلد یا فصل پژوهشی در این مرحله Complete اعلام نشده است. نخستین هدف، تثبیت معماری پژوهش و سازوکار بازیابی مستقل از گفتگو است.

## اصول بنیادین

1. **محدودیت دامنهٔ مخزن:** فقط همین مخزن مجاز به بررسی، خواندن، جستجو یا تغییر است. سایر مخازن حساب GitHub نباید فهرست، خوانده، مقایسه یا تغییر داده شوند، مگر با مجوز مستقل و صریح کاربر.
2. **Git به‌عنوان منبع حقیقت:** تصمیم‌ها، وضعیت کار، خلأها، منابع، آزمون‌ها و اقدامات بعدی باید در همین مخزن ثبت شوند؛ هیچ اطلاعات حیاتی نباید فقط در تاریخچهٔ گفتگو باقی بماند.
3. **علمی بودن به‌جای ادعای تبلیغاتی:** جامعیت با ماتریس پوشش، منابع قابل ردیابی و ممیزی نشان داده می‌شود؛ نه با ادعای اثبات‌ناپذیر «برترین» یا «کامل‌ترین».
4. **تفکیک وضعیت فناوری:** Proposal، Draft، Specification، Implementation، Activation، Deployment و Adoption معانی متفاوت دارند.
5. **ثبت زمان و نسخه:** ادعاهای زمان‌حساس باید تاریخ انتشار منبع، تاریخ رخداد (در صورت تفاوت)، تاریخ دسترسی و نسخه/Commit مرتبط داشته باشند.
6. **منابع اولیه در اولویت:** استانداردها، BIP/BOLT/EIP/RFC، Whitepaperها، مقالات داوری‌شده، کد و آزمون‌های رسمی بر منابع ثانویه تقدم دارند.
7. **عدم قطعیت آشکار:** اختلاف علمی، فرضیات، محدودیت‌ها، خلأ شواهد و موارد حل‌نشده باید ثبت شوند.
8. **بدون جعل پیشرفت:** کاری که اجرا، خوانده، تست یا ممیزی نشده است نباید انجام‌شده گزارش شود.
9. **حفاظت از اسرار:** هیچ Seed، Private Key، Recovery Phrase، Credential، Token یا دادهٔ حساس نباید در مخزن ثبت شود.
10. **کیفیت بر حجم:** تکرار، متن پرکننده و انباشت بدون تحلیل و منبع معیار پیشرفت نیست.

## قلمرو دانشنامه

قلمرو، دست‌کم شامل حوزه‌های زیر است:

- تاریخ پول، بانکداری، نظام پرداخت، پول دیجیتال و تاریخ رمزنگاری
- مبانی ریاضی، نظریه اعداد، رمزنگاری متقارن/نامتقارن، هش، امضا، تعهد و اثبات
- شبکه‌های کامپیوتری، P2P، سیستم‌های توزیع‌شده، همگام‌سازی و تحمل خطا
- Blockchain و DLT، ساختار داده، مدل State، اجماع، شبکه، اجرا و دسترس‌پذیری داده
- Bitcoin، Whitepaper، Node، Transaction، UTXO، Script، Mempool، Block، Mining و Fee Market
- SegWit، Taproot، Schnorr، Tapscript، BIPها و سازگاری ارتقاها
- Lightning و دیگر لایه‌های دوم و کانال‌های پرداخت
- سایر شبکه‌ها، مدل حساب، EVM، ماشین‌های مجازی و Runtimeها
- Smart Contract، Token، NFT، Stablecoin و دارایی‌های توکنیزه‌شده
- Sidechain، Rollup، Modular Blockchain، Interoperability و Data Availability
- Wallet، Seed، Entropy، HD Derivation، Custody، Cold Storage، HSM، Multisig و MPC
- CEX، DEX، AMM، DeFi، Staking، Lending، Oracle، MEV و اقتصاد پروتکل
- Transfer، Exchange، Swap، Atomic Swap، Bridge، Cross-chain و Cross-layer
- Privacy، تحلیل زنجیره، هویت، ردیابی و نشت داده
- امنیت فنی، اقتصادی، عملیاتی، سازمانی و زنجیرهٔ تأمین
- Quantum Computing، AI، Post-Quantum Cryptography و برنامه‌های مهاجرت
- استانداردها، مقررات و تفاوت حوزه‌های قضایی همراه با تاریخ اعتبار

طبقه‌بندی کامل‌تر در [MASTER_TAXONOMY.md](00-project-control/MASTER_TAXONOMY.md) نگه‌داری می‌شود.

## نقاط عطف

| Milestone | هدف | معیار خروج |
|---|---|---|
| M0 | بنیاد مخزن، منشور، ساختار و تداوم | اسناد کنترل، قالب فصل، سیاست منابع، وضعیت و دستور بازیابی ثبت و بازبینی شوند |
| M1 | Taxonomy، پیش‌نیازها و نقشهٔ مفهومی | نقشهٔ وابستگی و ماتریس پوشش پایه تکمیل شوند |
| M2 | تاریخچه، مبانی، رمزنگاری و سیستم‌های توزیع‌شده | فصل‌های پایه مستند و منبع‌دار شوند |
| M3 | معماری Blockchain و Protocolها | مدل‌های داده، شبکه، اجماع و اجرا تطبیقی تحلیل شوند |
| M4 | Bitcoin، Mining، SegWit، Taproot و Lightning | اسناد فنی و پیاده‌سازی‌ها تطبیق داده شوند |
| M5 | شبکه‌ها، قراردادها، دارایی‌ها و مقیاس‌پذیری | معماری‌ها و Trade-offها پوشش داده شوند |
| M6 | Wallet، Custody، Transfer، Swap و Cross-chain | مدل اعتماد، تسویه و ریسک ممیزی شوند |
| M7 | Security، Privacy، Quantum و AI | Threat Model و مسیرهای مهاجرت ثبت شوند |
| M8 | تلفیق، ممیزی و انتشار | ممیزی علمی، فنی و ساختاری و نسخهٔ پایدار تکمیل شود |

## پروتکل شروع هر سشن جدید

**پیش از تولید یا تغییر محتوا:**

1. فقط همین مخزن را بازبینی کنید.
2. [SESSION_RESUME.md](SESSION_RESUME.md) را کامل بخوانید.
3. [WORK_STATE.md](00-project-control/WORK_STATE.md)، [NEXT_ACTION.md](00-project-control/NEXT_ACTION.md)، [ROADMAP.md](00-project-control/ROADMAP.md) و [DECISION_LOG.md](00-project-control/DECISION_LOG.md) را بخوانید.
4. Commit ثبت‌شده در Work State را با آخرین Commit شاخهٔ `main` تطبیق دهید.
5. فایل‌های ناقص، آزمون‌های باز و آخرین تغییرات را فقط در همین مخزن بررسی کنید.
6. دقیقاً از NEXT_ACTION ادامه دهید؛ محتوای تکمیل‌شده را بی‌دلیل تکرار نکنید.
7. پس از هر واحد کاری منسجم، آزمون‌ها و ارجاعات را بررسی و تمام اسناد وضعیت را به‌روزرسانی و Commit کنید.

اگر اسناد یا تاریخچه با هم تعارض داشتند، حدس نزنید؛ تعارض را ثبت و قبل از تغییر محتوای پژوهشی حل کنید.

## اسناد کنترل

- [دستور بازیابی مستقل از سشن](SESSION_RESUME.md)
- [منشور پروژه](00-project-control/PROJECT_CHARTER.md)
- [وضعیت جاری](00-project-control/WORK_STATE.md)
- [اقدام بعدی](00-project-control/NEXT_ACTION.md)
- [نقشهٔ راه](00-project-control/ROADMAP.md)
- [طبقه‌بندی مادر](00-project-control/MASTER_TAXONOMY.md)
- [روش‌شناسی پژوهش](00-project-control/RESEARCH_METHODOLOGY.md)
- [سیاست منابع و استناد](00-project-control/SOURCE_POLICY.md)
- [دفتر تصمیم‌ها](00-project-control/DECISION_LOG.md)
- [ماتریس پوشش](00-project-control/COVERAGE_MATRIX.csv)
- [الگوی فصل](00-project-control/CHAPTER_TEMPLATE.md)
- [کیفیت و انتشار](00-project-control/QUALITY_AND_RELEASE.md)
- [گزارش ممیزی راه‌اندازی](00-project-control/BOOTSTRAP_QA.md)
- [رجیستر منابع](00-project-control/SOURCE_REGISTER.md)
- [رجیستر ادعاها](00-project-control/CLAIMS_REGISTER.md)
- [تاریخچهٔ تغییرات](00-project-control/CHANGELOG.md)

## M2 foundation chapters

- [M2 Foundations index](02-foundations/README.md)
- [M2-FOUND-01 QA report](02-foundations/M2-FOUND-01_QA.md)
- [M2-FOUND-02 — History of cryptography and digital cash](02-foundations/02_HISTORY_OF_CRYPTOGRAPHY_AND_DIGITAL_CASH_FA.md)
- [M2-FOUND-02 QA report](02-foundations/M2-FOUND-02_QA.md)
- [M2-FOUND-03 — Computer-science foundations](02-foundations/03_COMPUTER_SCIENCE_FOUNDATIONS_FA.md)
- [M2-FOUND-03 QA report](02-foundations/M2-FOUND-03_QA.md)
- [M2-FOUND-04 — Mathematics, number theory and algebra](02-foundations/04_MATHEMATICS_NUMBER_THEORY_AND_ALGEBRA_FA.md)
- [M2-FOUND-04 QA report](02-foundations/M2-FOUND-04_QA.md)

- [M2-FOUND-01 — Money, payment and settlement](02-foundations/01_MONEY_PAYMENT_AND_SETTLEMENT_FA.md) (DRAFTED)

## Architecture workstream

- [Architecture workstream index](01-architecture/README.md)
- [230-topic catalogue](01-architecture/TOPIC_CATALOGUE.md)
- [Domain boundaries and category-error guardrails](01-architecture/DOMAIN_BOUNDARIES.md)
- [High-level dependency graph](01-architecture/DEPENDENCY_MAP.mmd)
- [Prerequisite-aware research sequence](01-architecture/RESEARCH_SEQUENCE.md)
- [M1-TAX-01 validation report](01-architecture/M1-TAX-01_QA.md)
- [M1-TAX-03 conceptual dependency review](01-architecture/M1-TAX-03_REVIEW.md)
- [Foundation gap analysis](01-architecture/FOUNDATION_GAP_ANALYSIS.md)
- [External prerequisites and reader assumptions](01-architecture/EXTERNAL_PREREQUISITES.md)
- [Topic-level dependency edges (CSV)](01-architecture/TOPIC_DEPENDENCIES.csv)
- [Prerequisite assessment register](01-architecture/TOPIC_PREREQUISITE_REVIEW.csv)
- [Dependency audit report](01-architecture/DEPENDENCY_AUDIT.md)
- [Original-request traceability matrix](01-architecture/REQUEST_TRACEABILITY_MATRIX.csv)
- [Dependency type policy](00-project-control/DEPENDENCY_TYPE_POLICY.md)

## زبان و استاندارد نگارش

زبان توضیحات فارسی معیار است. در نخستین کاربرد، اصطلاح canonical انگلیسی و مخفف آن حفظ می‌شود. نام استانداردها، الگوریتم‌ها، توابع، فیلدها، opcodeها، ساختارهای داده و شناسه‌های پروتکل نباید به شکلی ترجمه شوند که معنای فنی تغییر کند.

## مجوز و حقوق محتوا

محتوای دانشنامه باید نگارش و تحلیل اصیل باشد. منابع ثالث با ارجاع و پیوند معرفی می‌شوند؛ بازتولید کامل متون دارای حق نشر بدون مجوز مجاز نیست. مجوز نهایی محتوا پیش از انتشار نسخهٔ پایدار تعیین می‌شود.

---

**برای بازیابی دقیق پروژه در سشن جدید، از SESSION_RESUME.md آغاز کنید.**

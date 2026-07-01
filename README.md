# CRIS
سامانه جامع نیروهای پیمانکاری نفت
# مستندات جامع سیستم CRIS برای AI

## شناسایی پروژه

**نام سیستم:** CRIS (Contract & Resource Information System)  
**نوع پروژه:** ASP.NET Core 9.0 **Razor Pages** Web Application  
**هدف:** سیستم جامع مدیریت پرسنل، قراردادها و گردش کار onboarding با قابلیت تایید چندسطحی  
**مسیر:** D:\programming\SourceBaz\CRIS\CRIS\  
**فایل Solution:** CRIS.sln  
**فایل پروژه:** CRIS.csproj  
**Target Framework:** .NET 9.0  
**وضعیت:** Active & Functioning (Last Updated: 2026-07-01)
**محیط Visual Studio:** Community 2026 (18.8.0-insiders)

---

## خلاصه آمار پروژه

| بخش | تعداد | توضیح |
|------|--------|---------|
| **Controllers** | 14 | HomeController, PersonelController, WorkerProfileController, InboxController, ContractController, ContractorController, OrganizationController, AttachmentController, UserController, UserSyncController, RoleController, OperatorController, WorkerProfileController, WorkflowSectionFlagControllerController |
| **Services** | 9 (implementations) + 7 (interfaces) = 16 | FileService, AttachmentService, AuditService, PersonelService, WorkerWorkflowService, WorkflowSectionFlagService, OrgScopeService, KpiService, DbInitializer + service interfaces under Services\Interfaces |
| **Service Interfaces** | 7 | IFileService, IAttachmentService, IKpiService, IOrgScopeService, IPersonelService, IWorkerWorkflowService, IWorkflowSectionFlagService (IAuditService محدود) |
| **Entity Models** | 31 | جمع Workers, Families, Educations, BankAccounts, InsuranceHistories, VeteranInfos, Addresses, Attachments, Contractors, Contracts, Organizations, Workflow Entities, Payroll, Finance, Reports, Audit |
| **ViewModels** | 19 | 9 Step ViewModels + Dashboard ViewModels + Inbox + WorkerProfile + Contract + ServiceResult |
| **Razor Views** | 45+ | Step1-Step9 + Index + Profile + Shared Components + Areas/Identity Pages |
| **Database Schemas** | 5+ | Personel, BaseInfo, Contractors, Identity, (Workflow/Finance/Payroll اگر جداگانه) |
| **DbSets** | 23 | Workers, WorkerFamilies, WorkerEducations, BankAccounts, InsuranceHistories, VeteranInfos, Addresses, Attachments, Contractors, Contracts, Organizations, Workflow, Payroll, Finance, Reports, Audit |

---

## 1. معماری و Stack فناوری

### Backend Stack
- **Framework:** ASP.NET Core 9.0 (Microsoft.NET.Sdk.Web)
- **ORM:** Entity Framework Core 9.0
- **Database:** SQL Server (پشتیبانی SQLite برای Development)
- **Authentication:** ASP.NET Core Identity (IdentityDbContext)
- **Security:** DNTCaptcha.Core
- **Pattern:** Razor Pages + MVC Controllers (جاموجو)

### کلیدی‌ترین پکیج‌ها
```
Microsoft.AspNetCore.Identity.EntityFrameworkCore
Microsoft.AspNetCore.Identity.UI
Microsoft.EntityFrameworkCore.SqlServer
Microsoft.EntityFrameworkCore.Sqlite
Microsoft.EntityFrameworkCore.Tools
Microsoft.AspNetCore.Diagnostics.EntityFrameworkCore
DNTCaptcha.Core
```

### Frontend Pattern
- **Razor Views** (نه Blazor)
- **Bootstrap** + **RTL Support** (راست به چپ)
- **jQuery** برای validation و dynamic interactions
- **Stepper Component** برای wizard navigation
- **Dynamic Table Component** برای CRUD بخش‌های چندگانه

---

## 2. ساختار پایگاه داده

### Schemas و Tables

**Schema: Personel** (Default)
```
- Workers (PK: NationalCode)
- WorkerFamilies (PK: Id, FK: WorkerNationalCode)
- WorkerEducations (PK: Id, FK: WorkerNationalCode)
- WorkerBankAccounts (PK: Id, FK: WorkerNationalCode)
- WorkerInsuranceHistories (PK: Id, FK: WorkerNationalCode)
- WorkerVeteranInfos (PK: Id, FK: WorkerNationalCode)
- WorkerAddresses (PK: Id, FK: WorkerNationalCode)
```

**Schema: BaseInfo**
```
- attachments (PK: Id, FK: WorkerNationalCode, StepNumber)
- orgCompanies (PK: CoCode)
- orgManagements (PK: ManCode, FK: CoCode)
- orgOrganizations (PK: OrgCode, FK: ManCode)
- orgDepartments (PK: DepCode+OrgCode, FK: OrgCode)
- orgSections (FK: DepCode+OrgCode)
```

**Schema: Contractors**
```
- Contractors (PK: ContractorCompanyCode)
- Contracts (PK: ContractNumber, FK: ContractorCompanyCode)
```

**Schema: Identity** (جداگانه)
```
- Users
- Roles
- UserRoles
- UserClaims
- UserLogins
- RoleClaims
- UserTokens
```

**Schema: Personel** (ادامه)
```
- WorkflowDefinitions
- WorkflowStepDefinitions
- WorkflowInstances
- WorkflowSteps
- WorkItems
- WorkflowSectionFlags
- Notifications
- PayrollRecords
- FinanceTransactions
- AuditLogs
- Reports (اگر جداگانه)
```

### Entity Relationships

```
Worker (1:N) → WorkerFamilies (Cascade Delete)
Worker (1:N) → WorkerEducations (Cascade Delete)
Worker (1:N) → WorkerBankAccounts (Cascade Delete)
Worker (1:N) → WorkerInsuranceHistories (Cascade Delete)
Worker (1:N) → WorkerVeteranInfos (Cascade Delete)
Worker (1:N) → WorkerAddresses (Cascade Delete)
Worker (1:N) → Attachments (Cascade Delete)
Worker (1:1) → Contract (Restrict Delete)

OrgCompany (1:N) → OrgManagement (Restrict)
OrgManagement (1:N) → OrgOrganization (Restrict)
OrgOrganization (1:N) → OrgDepartment (Restrict)
OrgDepartment (1:N) → OrgSection (Restrict)

Contractor (1:N) → Contracts (Restrict)

ApplicationUser (N:1) → OrgCompany (Restrict)
ApplicationUser (N:1) → OrgManagement (Restrict)
ApplicationUser (N:1) → OrgOrganization (Restrict)
ApplicationUser (N:1) → OrgDepartment (Restrict, Composite FK)
```

### Worker Entity (Core)

**Primary Key:** `NationalCode` (کد ملی)

**Fields:**
- NationalCode (PK, Required)
- FirstName (Required)
- LastName (Required)
- ContractNumber (FK → Contract, Required)
- EmploymentStatus (Required)
- MaritalStatus (Required)
- DependencyStatus (Required)
- GuardianStatus (Required)
- Gender (Required)

**Collections:**
- Families (WorkerFamily[])
- Educations (WorkerEducation[])
- BankAccounts (WorkerBankAccount[])
- WorkerInsuranceHistories (WorkerInsuranceHistory[])
- WorkerVeteranInfos (WorkerVeteranInfo[])
- Addresses (WorkerAddress[])
- WorkerAttachments (Attachment[])

### Attachment Entity

**Table:** `BaseInfo.attachments`

```
- Id (PK)
- FileContent (Required, varbinary)
- ContentType (Optional, MIME type)
- UploadedByUserId (Optional)
- WorkerNationalCode (FK, Required)
- StepNumber (Required) // شماره مرحله wizard
- Name (Required) // نام فایل - الزامی است
- UploadDate (Required)

Index: (WorkerNationalCode, StepNumber)
```

### Contractor و Contract

**Contractor Entity:**
- ContractorCompanyCode (PK)
- [سایر فیلد‌های شرکت]

**Contract Entity:**
- ContractNumber (PK)
- ContractorCompanyCode (FK)
- Relationships: (1:N) with Workers via Worker.ContractNumber

---

## 3. لایه‌های معماری

### 3.1 Controllers (13 عدد)

| Controller | مسئولیت | نقش‌های مجاز |
|-----------|---------|-------------|
| `HomeController` | Dashboard و صفحات عمومی | همه |
| `PersonelController` | Wizard 9 مرحله‌ای ثبت پرسنل (Create/Edit) | اموال اداری، منابع انسانی |
| `WorkerProfileController` | نمایش پروفایل پرسنل + Tab-based view | پرسنل |
| `InboxController` | صندوق ورودی تایید‌کنندهگان | بر اساس نقش workflow |
| `ContractController` | مدیریت قراردادها (Index, Create, Edit, Delete) | اموال اداری، منابع انسانی |
| `ContractorController` | مدیریت پیمانکاران | اموال اداری، منابع انسانی |
| `OrganizationController` | مدیریت ساختار سازمانی | مدیران |
| `AttachmentController` | آپلود/دانلود امن فایل | کاربران احراز هویت شده |
| `UserController` | مدیریت کاربران (Index, Create, Edit, Delete) | ادمین |
| `UserSyncController` | هم‌گام‌سازی کاربران | ادمین |
| `RoleController` | مدیریت نقش‌ها | ادمین |
| `OperatorController` | عملیات مدیریتی | اپراتور |
| `WorkflowSectionFlagControllerController` | مدیریت flags بخش‌های workflow | بر اساس نقش |

### 3.2 Services (9 عدد + DbInitializer)

**ثبت در Program.cs:**
```csharp
builder.Services.AddScoped<IFileService, FileService>();
builder.Services.AddScoped<IAttachmentService, AttachmentService>();
builder.Services.AddScoped<IAuditService, AuditService>();
builder.Services.AddScoped<IPersonelService, PersonelService>();
builder.Services.AddScoped<IWorkerWorkflowService, WorkerWorkflowService>();
builder.Services.AddScoped<IWorkflowSectionFlagService, WorkflowSectionFlagService>();
builder.Services.AddScoped<IOrgScopeService, OrgScopeService>();
builder.Services.AddScoped<IKpiService, KpiService>();
builder.Services.AddScoped<DbInitializer>();
```

| Service | مسئولیت | مکان |
|---------|---------|------|
| `FileService` | ذخیره/بازیابی فایل از دیتابیس | Services\Storage\FileService.cs |
| `AttachmentService` | مدیریت منطق پیوست‌ها، اعتبارسنجی فایل | Services\Storage\AttachmentService.cs |
| `AuditService` | ثبت تاریخچه تغییرات برای audit trail | Services\AuditService.cs |
| `PersonelService` | منطق کسب‌وکار پرسنل، orchestration wizard | Services\Personel\PersonelService.cs |
| `WorkerWorkflowService` | مدیریت گردش کار تایید و انتقال بین مراحل | Services\Workflow\WorkerWorkflowService.cs |
| `WorkflowSectionFlagService` | مدیریت flags بخش‌های workflow | Services\Workflow\WorkflowSectionFlagService.cs |
| `OrgScopeService` | مدیریت دسترسی سازمانی | Services\OrgScopeService.cs |
| `KpiService` | محاسبه KPI و داشبورد | Services\Dashboard\KpiService.cs |
| `DbInitializer` | مقدار دهی اولیه دیتابیس | Services\DbInitializer.cs |

**Service Interfaces Location:** Services\Interfaces\

---

## 4. Entity Models (31 عدد)

### Worker Models (8 عدد)
```
Models\Worker\
├── Worker.cs
├── WorkerFamily.cs / WorkerFamilyMember.cs
├── WorkerEducation.cs
├── WorkerBankAccount.cs
├── WorkerInsuranceHistory.cs
├── WorkerVeteranInfo.cs
├── WorkerAddress.cs
└── Attachment.cs
```

### Organization Models (5 عدد)
```
Organization\
├── OrgCompany.cs
├── OrgManagement.cs
├── OrgOrganization.cs
├── OrgDepartment.cs
└── OrgSection.cs
```

### Contractor Models (2 عدد)
```
Contractors\
├── Contractor.cs
└── Contract.cs
```

### Workflow Models (9+ عدد)
```
Workflow\
├── WorkflowDefinition.cs
├── WorkflowStepDefinition.cs
├── WorkflowInstance.cs
├── WorkflowStep.cs
├── WorkItem.cs
├── WorkflowStatus.cs
├── WorkItemStatus.cs
├── WorkflowSectionFlag.cs
└── Notification.cs
```

### Other Models
```
Models\
├── Dto\ApplicationUser.cs (IdentityUser derived)
├── Dto\ChangePasswordDto.cs
├── Dto\OrgLevel.cs
├── ErrorViewModel.cs

Finance\FinanceTransaction.cs
Payroll\PayrollRecord.cs
Reports\Report.cs
logs\AuditLog.cs
```

---

## 5. View Models (19 عدد)

### Personel Wizard (9 Step + 1 Attachment = 10)
```
ViewModel\Personel\Steps\
├── Step1PersonalInfoViewModel.cs (Single record)
├── Step2FamilyViewModel.cs (Dynamic Table)
├── Step3EducationViewModel.cs (Dynamic Table)
├── Step4BankInfoViewModel.cs (Single record)
├── Step5InsuranceHistoryViewModel.cs (Dynamic Table)
├── Step6VeteranInfoViewModel.cs (Single record)
├── Step7ContractInfoViewModel.cs (Single record + Contractor FK)
├── Step8AddressViewModel.cs (Single record)
├── Step9FinalConfirmViewModel.cs (Summary + Workflow)
└── StepAttachmentUploadViewModel.cs (File upload)
```

### Dashboard ViewModels (2)
```
ViewModel\Dashboard\
├── ExecutiveDashboardVm.cs
└── HrDashboardVm.cs
```

### Other ViewModels (7)
```
ViewModel\
├── ContractIndexViewModel.cs
├── WorkerProfileIndexViewModel.cs (+ 5 sub-ViewModels)
├── WorkItemInboxViewModel.cs
├── Inbox\InboxItemVm.cs
├── Inbox\InboxPageVm.cs
├── Personel\ServiceResult.cs
└── User\UserListItem.cs
```

---

## 6. Personel Wizard (9 مرحله‌ای)

### مراحل و ViewModels

| مرحله | عنوان | ViewModel | نوع داده | فحات |
|-------|--------|-----------|----------|------|
| **1** | مشخصات فردی | `Step1PersonalInfoViewModel` | Single record | Step1.cshtml |
| **2** | اعضای خانواده | `Step2FamilyViewModel` | **Dynamic Table** | Step2.cshtml |
| **3** | تحصیلات | `Step3EducationViewModel` | **Dynamic Table** | Step3.cshtml |
| **4** | اطلاعات بانکی | `Step4BankInfoViewModel` | Single record | Step4.cshtml |
| **5** | سوابق بیمه | `Step5InsuranceHistoryViewModel` | **Dynamic Table** | Step5.cshtml |
| **6** | ایثارگری | `Step6VeteranInfoViewModel` | Single record | Step6.cshtml |
| **7** | مشخصات قرارداد | `Step7ContractInfoViewModel` | Single record + Contractor FK | Step7.cshtml |
| **8** | آدرس | `Step8AddressViewModel` | Single record | Step8.cshtml |
| **9** | تایید نهایی | `Step9FinalConfirmViewModel` | خلاصه + ارسال | Step9.cshtml |
| **+** | فایل‌ها | `StepAttachmentUploadViewModel` | File upload | _AttachmentUploader.cshtml |

### رفتار Wizard

**قوانین اساسی:**
- ✅ **تمام فیلد‌ها Required هستند**
- ✅ اعتبارسنجی در سمت سرور و کلاینت
- ✅ انتقال به مرحله بعد فقط پس از تایید موفقیت‌آمیز مرحله جاری
- ✅ آپلود **نامحدود** فایل در هر مرحله
- ✅ ذخیره فایل‌ها در دیتابیس (جدول `attachments`)
- ✅ پیش‌نمایش مدارک آپلود شده
- ✅ **پشتیبانی کامل RTL** در تمام UI
- ✅ استفاده از `_Stepper.cshtml` برای نمایش پیشرفت
- ✅ استفاده از `_AttachmentUploader.cshtml` برای مدیریت فایل‌ها

### View Components

```
Views\Shared\
├── _Layout.cshtml              → قالب اصلی (RTL enabled)
├── _Stepper.cshtml             → نمایش گرافیکی مراحل
├── _AttachmentUploader.cshtml   → کامپوننت آپلود فایل
├── _Notification.cshtml        → پیام‌های سیستم
├── _ChangePasswordModal.cshtml  → تغییر رمز
├── _ValidationScriptsPartial.cshtml → اعتبارسنجی client-side
├── _LoginPartial.cshtml        → بخش ورود
├── _SectionAccountScripts.cshtml → اسکریپ‌ت‌های حساب
└── _SectionFlagIndicator.cshtml → نمایش flags

Views\Personel\
├── Index.cshtml                → فهرست پرسنل
├── Profile.cshtml              → نمایش پروفایل
├── Step1.cshtml through Step9.cshtml → 9 صفحه wizard
├── _PersonnelRows.cshtml       → نمایش ردیف‌های جدول
├── _ValidationScriptsPartial.cshtml → اعتبارسنجی
└── Shared\
	├── _Stepper.cshtml
	└── _AttachmentUploader.cshtml
```

---

## 7. سیستم Workflow و تایید

### Workflow Code
```
"PERSONEL_WIZARD_APPROVAL"
```

### مراحل Workflow برای ستاد

```
1. USER_CONFIRM
   ↓ (کاربر پروفایل را تایید می‌کند)

2. ADMIN_REVIEW
   ↓ (اموال اداری بررسی می‌کند)

3. HQ_HR_REVIEW
   ↓ (منابع انسانی ستاد بررسی می‌کند)

4. FINAL_APPROVED
   (تایید نهایی - پرونده قطعی می‌شود)
```

### مراحل Workflow برای شرکت‌های تابعه

```
1. USER_CONFIRM
   ↓

2. ADMIN_REVIEW
   ↓

3. SUBSIDIARY_REVIEW ← مرحله اضافی
   ↓ (بررسی توسط شرکت تابعه)

4. HQ_HR_REVIEW
   ↓

5. FINAL_APPROVED
```

**منطق تشخیص:**
```csharp
if (Worker.OrganizationName != "ستاد") {
	// اضافه کردن مرحله SUBSIDIARY_REVIEW
}
```

### متد‌های WorkerWorkflowService

```csharp
// شروع یا restart workflow
Task<ServiceResult> StartOrRestartAsync(int workerId, ClaimsPrincipal user)

// تایید مرحله فعلی و حرکت به بعد
Task<ServiceResult> ApproveCurrentStepAsync(int workerId, string? comment, ClaimsPrincipal user)

// رد مرحله و بازگشت به ADMIN_REVIEW
Task<ServiceResult> RejectCurrentStepAsync(int workerId, string reason, ClaimsPrincipal user)

// دریافت وضعیت فعلی
Task<WorkflowStatusDto> GetCurrentStatusAsync(int workerId)
```

### الزام جدید: سیستم رد اطلاعات تب‌های خاص

**سناریو:**
وقتی تایید‌کننده (مثلاً اموال اداری) یکی از تب‌های اطلاعاتی (مثلاً مدرک تحصیلی در Step 3) را **تایید نمی‌کند**:

1. ✅ سیستم باید **شماره مرحله (StepNumber)** مشکل‌دار را ثبت کند
2. ✅ یک **فیلد توضیحات اختیاری** از تایید‌کننده دریافت شود:
   ```csharp
   public string? RejectionComment { get; set; } // توضیحات رد
   public int? RejectedStepNumber { get; set; }  // شماره مرحله رد شده
   ```
3. ✅ پس از بازگشت پرونده به مرحله قبل، در **بالای همان مرحله مشکل‌دار** پیام هشدار نمایش داده شود:

**نمونه UI:**
```html
@if (Model.RejectedStepNumber == 3) {
	<div class="alert alert-warning" dir="rtl">
		<strong>⚠️ این بخش نیاز به بازبینی دارد</strong>
		<p>توضیحات تایید‌کننده: @Model.RejectionComment</p>
	</div>
}
```

4. ✅ اموال اداری (یا ایستگاه بعدی) در صفحه بررسی خود باید **به صورت برجسته** مطلع شود که کدام تب مشکل دارد:

```html
<!-- در صفحه Inbox یا بررسی -->
<div class="step-status">
	@if (item.RejectedStepNumber != null) {
		<span class="badge badge-danger">
			مرحله @item.RejectedStepNumber نیاز به بررسی مجدد
		</span>
	}
</div>
```

5. ✅ پیاده‌سازی در **WorkItem** یا **WorkflowStep**:
```csharp
public class WorkItem {
	// ...
	public int? RejectedStepNumber { get; set; }
	public string? RejectionComment { get; set; }
}
```

---

## 8. امنیت آپلود فایل (9 مرحله الزامی)

### فرمت‌های مجاز

**Images:** jpg, jpeg, png (حداکثر 5MB)
**Documents:** pdf (حداکثر 10MB)

### فرآیند امنیتی (به ترتیب اجرا)

```csharp
// 1. دریافت فایل
var file = Request.Form.Files[0];

// 2. بررسی اندازه
if (file.Length > maxSize) return BadRequest("حجم فایل بیش از حد مجاز است");

// 3. بررسی MIME Type واقعی (نه فقط پسوند)
var mimeType = file.ContentType;
if (!allowedMimeTypes.Contains(mimeType)) return BadRequest("فرمت فایل غیرمجاز");

// 4. بررسی پسوند
var extension = Path.GetExtension(file.FileName).ToLower();
if (!allowedExtensions.Contains(extension)) return BadRequest("پسوند غیرمجاز");

// 5. اسکن ویروس (استفاده از کتابخانه antivirus)
var scanResult = await _antivirusService.ScanAsync(file);
if (!scanResult.IsClean) return BadRequest("فایل آلوده شناسایی شد");

// 6. تغییر نام امن
var safeFileName = $"{Guid.NewGuid()}{extension}";

// 7. ذخیره خارج از public directory (در دیتابیس)
byte[] fileBytes;
using (var ms = new MemoryStream()) {
	await file.CopyToAsync(ms);
	fileBytes = ms.ToArray();
}

// 8. ذخیره در دیتابیس
var attachment = new Attachment {
	Name = file.FileName, // الزامی
	FileContent = fileBytes,
	ContentType = mimeType,
	WorkerNationalCode = workerId,
	StepNumber = stepNumber,
	UploadedByUserId = userId
};
await _context.Attachments.AddAsync(attachment);

// 9. ارائه از طریق endpoint امن (با authentication)
[Authorize]
public async Task<IActionResult> Download(int id) {
	var attachment = await _context.Attachments.FindAsync(id);
	// بررسی دسترسی کاربر
	return File(attachment.FileContent, attachment.ContentType, attachment.Name);
}
```

### پیش‌نمایش فایل‌ها

- **Images:** نمایش inline یا در modal
- **PDF:** استفاده از pdf.js

---

## 9. تنظیمات Security & Identity

### Password Policy
```csharp
options.Password.RequireDigit = true;
options.Password.RequireLowercase = true;
options.Password.RequireUppercase = true;
options.Password.RequiredLength = 6;
```

### محدودیت آپلود
```csharp
builder.Services.Configure<FormOptions>(options => {
	options.MultipartBodyLengthLimit = 10 * 1024 * 1024; // 10MB
});
```

### User Model
```csharp
public class ApplicationUser : IdentityUser {
	// Properties از IdentityUser
	// + Custom properties اگر اضافه شده باشند
}
```

### Schema جداگانه برای Identity
تمام جداول Identity در schema اختصاصی `Identity` قرار دارند.

---

## 10. ساختار دایرکتوری و فایل‌ها

### پوشه‌های اصلی

```
CRIS\
├── Areas\Identity\               # ASP.NET Core Identity Pages (30+ صفحه)
├── Controllers\                  # 13 Controller
│   ├── HomeController.cs
│   ├── PersonelController.cs
│   ├── WorkerProfileController.cs
│   ├── InboxController.cs
│   ├── ContractController.cs
│   ├── ContractorController.cs
│   ├── OrganizationController.cs
│   ├── AttachmentController.cs
│   ├── UserController.cs
│   ├── UserSyncController.cs
│   ├── RoleController.cs
│   ├── OperatorController.cs
│   └── WorkflowSectionFlagControllerController.cs
│
├── Data\                        # DbContext + Migrations + Seed
│   ├── CrisDbContext.cs
│   ├── Migrations\
│   │   ├── 20260625105655_start.cs
│   │   ├── 20260625145439_Add_WorkflowSectionFlags.cs
│   │   └── 20260625194511_AddSmartRejectFields.cs
│   └── Seed\
│       ├── IdentitySchemaInitializer.cs
│       ├── WorkflowSchemaInitializer.cs
│       └── WorkflowSeed.cs
│
├── Models\                      # 31+ Entity Models
│   ├── Dto\
│   │   ├── ApplicationUser.cs
│   │   ├── ChangePasswordDto.cs
│   │   └── OrgLevel.cs
│   ├── ErrorViewModel.cs
│   ├── Worker\
│   │   ├── Worker.cs
│   │   ├── WorkerFamily.cs / WorkerFamilyMember.cs
│   │   ├── WorkerEducation.cs
│   │   ├── WorkerBankAccount.cs
│   │   ├── WorkerInsuranceHistory.cs
│   │   ├── WorkerVeteranInfo.cs
│   │   ├── WorkerAddress.cs
│   │   └── Attachment.cs
│   ├── Organization\
│   │   ├── OrgCompany.cs
│   │   ├── OrgManagement.cs
│   │   ├── OrgOrganization.cs
│   │   ├── OrgDepartment.cs
│   │   └── OrgSection.cs
│   ├── Contractors\
│   │   ├── Contractor.cs
│   │   └── Contract.cs
│   ├── Workflow\
│   │   ├── WorkflowDefinition.cs
│   │   ├── WorkflowStepDefinition.cs
│   │   ├── WorkflowInstance.cs
│   │   ├── WorkflowStep.cs
│   │   ├── WorkItem.cs
│   │   ├── WorkflowStatus.cs
│   │   ├── WorkItemStatus.cs
│   │   ├── WorkflowSectionFlag.cs
│   │   └── Notification.cs
│   ├── Finance\FinanceTransaction.cs
│   ├── Payroll\PayrollRecord.cs
│   ├── Reports\Report.cs
│   └── logs\AuditLog.cs
│
├── Services\                    # 9 Service + DbInitializer
│   ├── Interfaces\
│   │   ├── IFileService.cs
│   │   ├── IAttachmentService.cs
│   │   ├── IKpiService.cs
│   │   ├── IOrgScopeService.cs
│   │   ├── Personel\IPersonelService.cs
│   │   ├── Workflow\IWorkerWorkflowService.cs
│   │   └── Workflow\IWorkflowSectionFlagService.cs
│   ├── Storage\
│   │   ├── FileService.cs
│   │   └── AttachmentService.cs
│   ├── Personel\
│   │   └── PersonelService.cs
│   ├── Workflow\
│   │   ├── WorkerWorkflowService.cs
│   │   └── WorkflowSectionFlagService.cs
│   ├── Dashboard\
│   │   └── KpiService.cs
│   ├── AuditService.cs
│   ├── OrgScopeService.cs
│   └── DbInitializer.cs
│
├── ViewModel\                   # 19 ViewModel
│   ├── Personel\Steps\
│   │   ├── Step1PersonalInfoViewModel.cs
│   │   ├── Step2FamilyViewModel.cs
│   │   ├── Step3EducationViewModel.cs
│   │   ├── Step4BankInfoViewModel.cs
│   │   ├── Step5InsuranceHistoryViewModel.cs
│   │   ├── Step6VeteranInfoViewModel.cs
│   │   ├── Step7ContractInfoViewModel.cs
│   │   ├── Step8AddressViewModel.cs
│   │   ├── Step9FinalConfirmViewModel.cs
│   │   └── StepAttachmentUploadViewModel.cs
│   ├── Dashboard\
│   │   ├── ExecutiveDashboardVm.cs
│   │   └── HrDashboardVm.cs
│   ├── ContractIndexViewModel.cs
│   ├── WorkerProfileIndexViewModel.cs
│   ├── WorkItemInboxViewModel.cs
│   ├── Inbox\
│   │   ├── InboxItemVm.cs
│   │   └── InboxPageVm.cs
│   ├── User\UserListItem.cs
│   └── Personel\ServiceResult.cs
│
├── Views\                       # 45+ Razor Views
│   ├── Shared\
│   │   ├── _Layout.cshtml
│   │   ├── _Stepper.cshtml
│   │   ├── _AttachmentUploader.cshtml
│   │   ├── _Notification.cshtml
│   │   ├── _ChangePasswordModal.cshtml
│   │   ├── _LoginPartial.cshtml
│   │   ├── _ValidationScriptsPartial.cshtml
│   │   └── [+10 other components]
│   ├── Personel\
│   │   ├── Index.cshtml
│   │   ├── Profile.cshtml
│   │   ├── Step1.cshtml to Step9.cshtml
│   │   ├── _PersonnelRows.cshtml
│   │   ├── _ValidationScriptsPartial.cshtml
│   │   └── Shared\
│   │       ├── _Stepper.cshtml
│   │       └── _AttachmentUploader.cshtml
│   ├── Home\
│   │   ├── Index.cshtml
│   │   ├── About.cshtml
│   │   ├── FAQ.cshtml
│   │   └── Privacy.cshtml
│   ├── Contractor\Index.cshtml
│   ├── Contract\Index.cshtml
│   ├── Inbox\Index.cshtml
│   ├── Organization\Index.cshtml
│   ├── User\Index.cshtml
│   ├── Role\Index.cshtml
│   ├── WorkerProfile\Index.cshtml
│   ├── WorkItem\Index.cshtml
│   ├── Operator\Index.cshtml
│   ├── Notification\Index.cshtml
│   ├── _ViewStart.cshtml
│   ├── _ViewImports.cshtml
│   └── [Areas\Identity\Pages\ - 30+ Identity pages]
│
├── Utilities\                   # 3 Utility Class
│   ├── CUtility.cs
│   ├── DateHelper.cs
│   └── PagingExtensions.cs
│
├── Middleware\                  # 2 Middleware
│   ├── SecurityHeadersMiddleware.cs
│   └── SessionActivityMiddleware.cs
│
├── wwwroot\                     # Static Assets (CSS, JS, Images, Fonts, Plugins)
│   ├── assets\css\ (8+ CSS files)
│   ├── assets\js\ (10+ JS files)
│   ├── assets\images\ (Avatars, Themes, Icons, Errors, Login)
│   ├── assets\fonts\ (Web fonts: vazir, IRANSans, etc.)
│   ├── assets\flags\ (400+ country flags)
│   ├── assets\plugins\ (20+ jQuery plugins)
│   ├── css\
│   │   ├── app.css
│   │   ├── bootstrap.min.css
│   │   ├── personel-wizard.css
│   │   ├── dark-theme.css
│   │   └── [+5 themes]
│   ├── js\
│   │   ├── app.js
│   │   ├── personel-wizard.js
│   │   ├── section-flags.js
│   │   ├── workflow-flag-manager.js
│   │   └── [+10 other scripts]
│   └── favicon.ico
│
├── Properties\
│   ├── launchSettings.json
│   ├── serviceDependencies.json
│   ├── serviceDependencies.local.json
│   └── PublishProfiles\FolderProfile.pubxml
│
├── logs\                        # AuditLog.cs + 100+ stdout_*.log files
│
├── .github\
│   └── copilot-instructions.md
│
├── appsettings.json
├── appsettings.Development.json
├── CRIS.csproj
├── CRIS.sln
├── Program.cs
├── web.config
├── CRIS.txt
├── RecognitionCRIS.txt          # THIS DOCUMENTATION FILE
└── README.md (if exists)
```

---

## 11. فایل‌های مهم

### Program.cs
- تنظیم DbContext و Connection String
- ثبت Services (DI)
- تنظیم Authentication و Authorization
- تنظیم Middleware
- تنظیم CORS و Security Headers

### CrisDbContext.cs
- تعریف DbSets (23 عدد)
- تنظیم Fluent API و Relationships
- کارپای (Seed Data)
- Schema Configuration (5+ schemas)

### appsettings.json
- تنظیمات برنامه
- Connection Strings
- Logging Configuration

### CRIS.csproj
- Target Framework: net9.0
- NuGet Packages
- تهیه‌کننده و وابستگی‌ها

---

## 12. UI/UX و RTL

### الزامات طراحی
- ✅ **تمام متن‌ها، پیام‌ها، label‌ها به فارسی**
- ✅ **dir="rtl"** در تمام صفحات
- ✅ فونت فارسی (Vazir, IRANSans)
- ✅ Stepper زیبا و واضح
- ✅ دکمه‌های قبل/بعد در جای صحیح (راست/چپ معکوس)
- ✅ فرم‌های منظم و خوانا
- ✅ پیام‌های validation فارسی
- ✅ پیش‌نمایش فایل‌ها
- ✅ صفحه پروفایل زیبا
- ✅ Dashboard با KPIs و نمودارها
- ✅ Dynamic Tables برای داده‌های چندگانه

### صفحه پروفایل پرسنل
- نمایش تمیز و جذاب تمام اطلاعات ثبت شده
- **قابل مشاهده برای نقش: پرسنل**
- Responsive و mobile-friendly
- پشتیبانی کامل RTL

---

## 13. قوانین کدنویسی

### الزامات
- ❌ **از Area استفاده نشود**
- ✅ تمام فیلد‌ها **Required**
- ✅ اعتبارسنجی server-side و client-side
- ✅ Dynamic Table برای بخش‌های چندگانه
- ✅ فیلد `Name` در Attachment الزامی
- ✅ ارتباط صحیح با Contractors
- ✅ عدم استفاده از Area
- ✅ Clean code و نام‌گذاری معنادار
- ✅ Separation of concerns
- ✅ Error handling جامع
- ✅ کامنت‌های فارسی در جاهای ضروری
- ❌ هیچ TODO یا placeholder در کد
- ✅ Production-ready code

### استفاده از Dynamic Table
برای بخش‌های چندگانه (اعضای خانواده، تحصیلات، سوابق بیمه):
```javascript
// CRUD operations در سمت کلاینت
// Add, Edit, Delete rows dynamically
// Submit به سرور به صورت List<T>
```

---

## 14. Static Files و Assets

### CSS Files (10+)
- wwwroot\css\app.css
- wwwroot\css\bootstrap.min.css
- wwwroot\css\personel-wizard.css
- wwwroot\css\dark-theme.css
- wwwroot\css\semi-dark.css

### JavaScript Files (10+)
- wwwroot\js\app.js
- wwwroot\js\personel-wizard.js
- wwwroot\js\section-flags.js
- wwwroot\js\workflow-flag-manager.js

### Plugins (20+)
- bs-stepper (Stepper Component)
- calendar-jallali (تقویم فارسی)
- ckeditor (ویرایشگر WYSIWYG)
- select2, datatable, cropper
- datetimepicker, fullcalendar
- highcharts, apexcharts, chartjs
- مدیریت فایل‌ها و تصاویر

---

## 15. Logs و Audit

### Location
```
logs\
├── AuditLog.cs
└── stdout_*.log (100+ files)
```

### Audit Logging
- ثبت تمام تغییرات در جدول `AuditLog`
- فیلد‌ها: UserId, Action, Entity, Timestamp, Changes
- استفاده از `AuditService`

---

## 16. Migrations

**موجود:** 3 migration
1. `20260625105655_start.cs` - اولیه
2. `20260625145439_Add_WorkflowSectionFlags.cs` - اضافه‌کردن flags
3. `20260625194511_AddSmartRejectFields.cs` - اضافه‌کردن فیلد‌های رد اطلاعات

---

## 17. چک‌لیست نهایی برای AI

### داده
- [✓] تمام property‌ها Required
- [✓] اعتبارسنجی server + client
- [✓] Dynamic Table برای بخش‌های چندگانه
- [✓] فیلد `Name` در Attachment الزامی
- [✓] ارتباط صحیح با Contractors
- [✓] عدم استفاده از Area

### Workflow
- [✓] مراحل مشخص شده پیاده‌سازی شوند
- [✓] تشخیص ستاد/تابعه و اضافه‌کردن SUBSIDIARY_REVIEW
- [✓] قابلیت رد تب خاص با ثبت StepNumber
- [✓] نمایش هشدار در تب مشکل‌دار
- [✓] نمایش وضعیت رد شده برای ایستگاه بعدی

### امنیت
- [✓] 9 مرحله امنیتی آپلود فایل
- [✓] ذخیره در دیتابیس
- [✓] Endpoint امن برای دانلود
- [✓] بررسی MIME type واقعی
- [✓] اسکن ویروس

### UI/UX
- [✓] RTL کامل
- [✓] تمام متن‌ها فارسی
- [✓] Stepper واضح
- [✓] پیش‌نمایش فایل‌ها
- [✓] صفحه پروفایل زیبا

### کیفیت کد
- [✓] Clean code
- [✓] No placeholder/TODO
- [✓] Production-ready
- [✓] خروجی شامل مسیر کامل فایل‌ها

---

## خلاصه برای AI Agent

این سیستم یک **وب اپلیکیشن ASP.NET Core 9.0 Razor Pages** است که:
- مدیریت **جامع اطلاعات پرسنل** در یک wizard 9 مرحله‌ای
- **گردش کار تایید چندسطحی** با تشخیص هوشمند ستاد/تابعه
- **امنیت سخت** در آپلود و ذخیره فایل‌ها
- **رابط کاربری کامل فارسی و RTL**
- **معماری لایه‌ای جداشده** برای قابل‌نگهداری‌بودن
- **پشتیبانی کامل برای Audit و Logging**

تمام بخش‌های داده، Workflow، امنیت و UI مستند شده‌اند تا AI بتواند به طور دقیق پروژه را درک و توسعه دهد.

---

**تاریخ آپدیت:** 2026-06
**وضعیت:** Complete و Updated Fully
**منطبق با:** CRIS.csproj، Program.cs، CrisDbContext.cs و تمام فایل‌های پروژه تا تاریخ آخرین اجرا

```

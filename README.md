# فارسی

---
## 🌟معرفی
 برنامه **`SPA (Single-Page Application)`** ارائه شده در یک تک فایل **`HTML`** به صورت **`Offline`**. بدون نیاز به **`کتابخانه`**، **`وابستگی`** و **`نصب`**.
 
 این برنامه به به عنوان یک بهیه ساز لایسنس، به شما خواهد گفت با تغییر نحوه تعریف Device ها در سامانه PAM، چگونه میتوانید در مصرف تعداد لایسنس صرفه جویی  کنید، بدون اینکه دسترسی اضافه ای برای کاربری ایجاد شود  یا پس از تجمیع Device ها، کاربری به یک مقصد  غیز مجاز، دسترسی داشته باشد.
 
 
## 🔑ویژگی‌های کلیدی
- کاملاً **`آفلاین`** 
- بدون نیاز به **`نصب`** 
- بدون نیاز به **`اینترنت`**  
- بدون نیاز به **`کتابخانه`**  
- ارائه شده در یک فایل **`HTML`**  
- قابل اجرا در تمام مرورگرهای مدرن  
- یکپارچگی کامل با CSV های Wallix

## 💎چه کاری انجام میدهد؟ 
- پیشنهاد بازتعریف Device ها به دو شیوه، **`باز تعریف دسترسی های کاربران`** و **`باز تعریف سرور های مقصد`**
- این برنامه به شما خواهد گفت  Target های تعریف شده در Wallix را به روش CIDR که در مستندات آن موجود است، تعریف کنید. در واقع با بررسی نحوه تعریف مقاصد فعلی در سامانه  و پیشنهاد تغییر آن میتونید از تجمیع دسترسی ها ار کاهش مصرف لایسنس بهره مند بشید. این برنامه با ایجاد یک درخت دو دویی و بررسی شاخه های آن در نهایت میگه یا **`دسترسی های هر کاربر رو برای همون کاربر تجمیع کنید`** یا **`دسترسی هایی که اکنون برای تعدادی کاربر مشخص وجو دارند، تجمیع بشوند`**. بهره وری خروجی این برنامه به شدت به ساختار شبکه سازمان و منطق اختصاص IP اون سازمان بستگی داره. که البته در فاز های بعدی برنامه ای برای مدیریت این موضوع وجود داره تا بشه بهرهوری این روش افزایش پیدا کنه.

## 💎خروجی چه خواهد بود؟ 
- خروجی این برنامه تعدادی CIDR جدید خواهد بود که بستگی به مدل پیاده سازی یا با توجه به کاربران میتونید خروجی رو مشاهده کنید یا با توجه به دسترسی های تعریف شده در سطح کلی سامانه


## 🛠️نحوه استفاده
 
1.در Wallix از منو سمت چپ وارد قسمت **`Import/Export → CSV`** بشوید.  

2.موارد زیر را تنظیم کنید:

🟥گزینه ![Field separator](https://img.shields.io/badge/-Field%20separator-ff0000?style=flat) را روی ![; (semicolon)](https://img.shields.io/badge/-%3B%20%28semicolon%29-007bff?style=flat) تنظیم کنید

🟥گزینه ![List separator](https://img.shields.io/badge/-List%20separator-ff0000?style=flat) را روی ![, (comma)](https://img.shields.io/badge/-%2C%20%28comma%29-007bff?style=flat)
 تنظیم کنید
  
  
3.گزینه‌های زیر را در قسمت Data انتخاب نمایید:  
- گزینه **`Authorizations`**
- گزینه **`Devices (or Resources or Targets)`**
- گزینه **`Target groups`**
- گزینه **`User groups`**
 

4.روی **`Export`** کلیک کنید. 
 
5.فایل **`HTML`** برنامه را از اینجا دانلود و در یک مرورگر مدرن باز کنید.  

6.فایل **`zip`** دانلود شده در **`مرحله 4`** را از حالت فشرده خارج و با **`Drag and Drop`** به برنامه بدهید.







# English

---

## 🌟Introduction
The **`SPA (Single-Page Application)`** provided in a single **`HTML`** file, works **`Offline`**. No need for **`libraries`**, **`dependencies`**, or **`installation`**.

This application serves as a license optimizer, guiding you on how to reduce license consumption by altering the way Devices are defined in the PAM system, without creating additional access for users or allowing unauthorized access after device consolidation.

## 🔑Key Features
- Fully **`Offline`**
- No need for **`Installation`**
- No need for **`Internet`**
- No need for **`Libraries`**
- Delivered in a single **`HTML`** file
- Compatible with all modern browsers
- Full integration with Wallix CSVs

## 💎What does it do?
- Suggests redefining Devices in two ways: **`redefining user access`** and **`redefining target servers`**
- The program will guide you to define Wallix targets using the CIDR method, which is available in its documentation. By analyzing the current target definitions in the system and suggesting changes, you can consolidate access and reduce license consumption. This program builds a binary tree and checks its branches, eventually telling you to either **`consolidate each user's access within that user`** or **`consolidate accesses currently defined for multiple specific users`**. The efficiency of this program’s output greatly depends on the network structure of the organization and its IP allocation logic. There will be future phases of the program to manage this issue and improve the efficiency of this approach.

## 💎What will the output be?
- The output of this program will be a number of new CIDRs that you can view either based on the users or according to the access levels defined at the system-wide level, depending on your implementation model.

## 🛠️How to Use

1. In Wallix, go to **`Import/Export → CSV`** from the left-hand menu.

2. Set the following options:

🟥Set the option ![Field separator](https://img.shields.io/badge/-Field%20separator-ff0000?style=flat) to ![; (semicolon)](https://img.shields.io/badge/-%3B%20%28semicolon%29-007bff?style=flat)

🟥Set the option ![List separator](https://img.shields.io/badge/-List%20separator-ff0000?style=flat) to ![, (comma)](https://img.shields.io/badge/-%2C%20%28comma%29-007bff?style=flat)

3. Select the following options under Data:

- **`Authorizations`**
- **`Devices (or Resources or Targets)`**
- **`Target groups`**
- **`User groups`**

4. Click on **`Export`**.

5. Download the **`HTML`** file of the program from here and open it in a modern browser.

6. Unzip the **`zip`** file downloaded in **Step 4** and **`Drag and Drop`** it into the program.


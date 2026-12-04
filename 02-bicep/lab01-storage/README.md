\# Lab 01: Deploy Storage Account with Bicep



\## الهدف

نشر Storage Account بـ Bicep، وفهم what-if وdeploy.



\## Architecture

Resource Group → Storage Account (Standard\_LRS, StorageV2, swedencentral)



\## التكلفة المتوقعة

تقريبًا صفر. الـ RG اتحذف بعد الـ lab.



\## الخطوات

1\. az group create -n <rg> -l swedencentral

2\. az deployment group what-if -g <rg> -f main.bicep

3\. az deployment group create -g <rg> -f main.bicep

4\. Cleanup: az group delete -n <rg> --yes



\## Verification

provisioningState: Succeeded



\## Exam Traps

\- Complete mode بيحذف الـ resources اللي مش في الـ template.

\- what-if ممكن يطلع false positives.



\## ملاحظة

الـ template بسيط، من غير minimumTlsVersion ولا allowBlobPublicAccess. هنزودهم في lab جاي.


# Cataclysm x Epic Fight Compatibility Mod

هذا المشروع جاهز لربط أسلحة مود **L_Ender's Cataclysm** مع حركات القتال في مود **Epic Fight**.

## طريقة البناء على GitHub (بدون كتابة أي كود)
1. أنشئ مستودع (Repository) جديد على GitHub.
2. فك ضغط هذا الملف وارفع جميع الملفات (بما فيها مجلد `.github` و `src`) إلى المستودع.
3. ادخل إلى تبويب **Actions** في المستودع.
4. ستجد عملية البناء `Build Mod` قد بدأت تلقائياً. بعد انتهائها، ادخل عليها وحمّل ملف `cataclysm-epicfight-compat-jar`.
5. ضع ملف الـ `.jar` الناتج داخل مجلد `mods` في اللعبة مع مودَي Epic Fight و L_Ender's Cataclysm.

## ملاحظة حول الاستخدام كـ Datapack مباشر
يمكنك أيضاً ضغط محتويات المجلد `src/main/resources` (أي `pack.mcmeta` ومجلد `data`) ووضعه مباشرة في مجلد `datapacks` داخل عالمك إذا كنت لا ترغب بتثبيته كمود `.jar`.

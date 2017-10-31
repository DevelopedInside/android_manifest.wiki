**Автор:** BeYkeRYkt (Vladimir Mikhaylov)

**Ветвь:** cm-14.1

Небольшая информация перед тем как собирать CM/LOS подобные прошивки для **Wileyfox Swift 2/Plus/X (marmite)**.

1. Перед сборкой нужной вам прошивки, проверьте в "default"-ном манифесте, используются ли **"hardware"**-ные исходники Qualcomm'а с репозиторий **LineageOS** (**msm8996**) - (https://github.com/LineageOS/android/blob/cm-14.1/snippets/cm.xml). Если же нет, то смените их на LineageOS в **"default.xml"** или **"roomservice.xml"**.

2. Проверьте, применены ли следующие коммиты в вашем ROM'e: 
- https://github.com/LineageOS/android/commit/64e1481a189d34c2e9fa603571f1158164e3654d
- https://github.com/LineageOS/android_vendor_cm/commit/161df0082cd923678cb1d68c8f2fec6f9e8d0b90

Если же нет, то примените их вручную или через git.

3. Для работы NFC необходимо подключить следующие репо:
- https://github.com/LineageOS/android_vendor_nxp-nfc_opensource_frameworks
- https://github.com/LineageOS/android_vendor_nxp-nfc_opensource_libnfc-nci
- https://github.com/LineageOS/android_vendor_nxp-nfc_opensource_Nfc

4. Появились проблемы ? 4PDA, XDA-Developers и Google/Yandex/Rambler/DuckDuckGo/Yahoo/Bing/Mail.ru/Спутник вам в помощь!
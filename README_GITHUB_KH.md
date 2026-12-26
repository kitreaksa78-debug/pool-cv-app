# របៀប Build APK លើ GitHub Actions (មិនបាច់ប្រើកុំព្យូទ័រ)

1. បង្កើត Repository ថ្មីមួយលើ GitHub.com (ឧទាហរណ៍៖ `pool-cv-app`)។
2. ពន្លា file ZIP នេះ រួច Upload **files និង folders ទាំងអស់ខាងក្នុង** (រួមទាំង `.github`, `app`, `build.gradle.kts`, `settings.gradle.kts`, `gradle.properties`) ចូលទៅក្នុង Repository នោះ។
3. ចុចចូលផ្ទាំង **Actions** នៅលើ GitHub។
4. វានឹង Build ដោយស្វ័យប្រវត្តិ (ឬចុច **Build Android APK → Run workflow**)។ រង់ចាំប្រហែល 2–4 នាទី រហូតដល់ចេញសញ្ញា ✅។
5. ចុចចូល Run នោះ ហើយអូសចុះក្រោមត្រង់ **Artifacts** → ចុចទាញយក **pool-cv-debug-apk**។
6. ពន្លា ZIP ដែលទាញយកបាន អ្នកនឹងឃើញ `app-debug.apk` សម្រាប់ដំឡើងលើទូរស័ព្ទ!

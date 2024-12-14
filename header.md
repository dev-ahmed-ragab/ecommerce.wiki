* نبداء بعمل layout 
* header


***

* نقوم بستيراد مكتبه npm i vite-plugin-svgr تساعدنا علي عرض الصور في  (vite)
* يستورده في ملف vit.config
*   "types": ["vite-plugin-pages/client"], ذاود السطر ده في ملف  tsconfig.json
* نقوم بستيراد مكتبه  npm i vite-tsconfig-paths تساعدنا في المسارات الطويلة
* import tsconfigPaths from 'vite-tsconfig-paths' زاود السطر ده في ملف vite-config.json
* ضيف السطور دي في ملف tsconfig.json
 // absolute path imports
  "compilerOptions": {
    "baseUrl": ".",
    "paths": {
      "@assets/*": ["src/assets/*"],
      "@components/*": ["src/components/*"],
      "@hooks/*": ["src/hooks/*"],
      "@pages/*": ["src/pages/*"],
      "@routes/*": ["src/routes/*"],
      "@store/*": ["src/store/*"],
      "@styles/*": ["src/styles/*"],
      "@layouts/*": ["src/layouts/*"],
      "@util/*": ["src/util/*"],
      "@services/*": ["src/services/*"]
    }
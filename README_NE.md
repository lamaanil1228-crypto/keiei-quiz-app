# 経営戦略論Ⅰ Quiz PWA

यो ZIP मा तपाईंको मूल 51 प्रश्न भएको HTML quiz लाई PWA मा Install गर्न आवश्यक फाइल थपिएको छ। मूल प्रश्न, उत्तर, explanation र quiz logic कायम राखिएको छ।

## iPhone मा install गर्ने तरिका
1. ZIP लाई Extract गर्नुहोस्।
2. `keiei-quiz-pwa` भित्रका सबै फाइल GitHub repository को root मा Upload गर्नुहोस्।
3. GitHub मा Settings → Pages खोल्नुहोस्।
4. Deploy from a branch छान्नुहोस्, `main` र `/ (root)` चयन गरेर Save गर्नुहोस्।
5. Pages ले दिएको `https://...github.io/.../` HTTPS URL iPhone को Safari मा खोल्नुहोस्।
6. Share → Add to Home Screen → Add थिच्नुहोस्।

पहिलो पटक खोल्दा Internet चाहिन्छ। Service worker ले App र पहिलो पटक लोड भएका बाह्य Tailwind/Google Fonts फाइल Cache गर्ने प्रयास गर्छ। त्यसपछि offline उपलब्धता पहिले सफलतापूर्वक cache भएका स्रोतहरूमा निर्भर हुन्छ।

## ध्यान दिनुहोस्
- iPhone मा Safari प्रयोग गर्नुहोस्; Chrome बाट Home Screen install विकल्प फरक/अनुपलब्ध हुन सक्छ।
- उत्तर/प्रगति हालको HTML को `localStorage` मा सोही browser/device मा सुरक्षित हुन्छ। अन्य फोनमा स्वतः Sync हुँदैन।
- GitHub Pages बाट निःशुल्क HTTPS hosting गर्न सकिन्छ।

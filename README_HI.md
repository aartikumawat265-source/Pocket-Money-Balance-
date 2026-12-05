# Pocket Money Balance — No-Fee Android + Node.js Starter

इस संस्करण में Login Fee और Registration Fee नहीं है। ₹59/₹199 शुल्क हटाए गए हैं।
इस प्रोजेक्ट में कोई payment collection या Razorpay checkout नहीं है।

## शामिल है
- Android native starter (Kotlin)
- Node.js + Express backend
- Demo loan application submission endpoint
- Demo application status endpoint

## Backend चलाएँ
1. Node.js LTS install करें।
2. `cd backend`
3. `npm install`
4. `.env.example` को `.env` में कॉपी करें।
5. `npm run dev`

Backend default port 3000 पर चलेगा।
- `GET /health`
- `POST /api/applications`
- `GET /api/applications/:id`

## Android चलाएँ
Android Studio में `android/` folder खोलें और Gradle sync करें।
`MainActivity.kt` में `API_BASE_URL` को अपने backend की reachable URL से बदलें।
Android emulator से local computer के backend तक पहुँचने के लिए सामान्यतः `http://10.0.2.2:3000/` इस्तेमाल होता है।
Release build में HTTPS आवश्यक है।

## महत्वपूर्ण
यह केवल demo starter है। आवेदन अभी memory में रखे जाते हैं और server restart पर मिट जाते हैं।
Production से पहले authentication/OTP, database, encrypted document upload, privacy notice,
consent records, rate limits, audit logs, monitoring, security testing और partner NBFC API
integration आवश्यक हैं। Loan approval/disbursement का दावा न करें।
किसी भी lender के साथ औपचारिक partnership और लागू RBI Digital Lending नियमों की compliance
सत्यापित किए बिना live lending शुरू न करें।

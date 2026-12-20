# Novel Website Starter

यह तुम्हारी novel website का पहला front-end starter है।

## अभी क्या तैयार है
- हिंदी में responsive homepage
- किताब का परिचय और cover-style visual
- मुफ्त अंश पढ़ने का section
- आगे की किताब खरीदने का placeholder section
- मोबाइल और desktop के लिए layout

## अभी क्या बाकी है (महत्वपूर्ण)
यह अभी live payment या PDF delivery system नहीं है।
- असली मुफ्त अंश को लेखक के final text से बदलना
- असली PDF को private storage में रखना
- Razorpay जैसे payment gateway का merchant account/KYC
- server-side payment verification (webhook/signature)
- सफल भुगतान के बाद ही सुरक्षित, समय-सीमित PDF download link देना
- admin login और किताब/कीमत बदलने की सुविधा
- privacy policy, terms, refund/contact details

**सुरक्षा:** PDF का private link सीधे HTML/JavaScript में कभी न डालें। केवल “payment successful” वाले browser redirect पर भरोसा न करें; server पर gateway signature/webhook verify करना जरूरी है।

## Local preview
`index.html` को browser में खोलें।

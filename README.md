# ITPEC FE Pseudocode Lab (Prototype)

မြန်မာဘာသာဖြင့် ITPEC FE အတွက် Pseudocode-first learning web app။

## ပါဝင်သောအရာများ
- မြန်မာလို သင်ခန်းစာခေါင်းစဉ် ၁၂ ခု
- Browser အတွင်း Pseudocode interpreter (INPUT, SET, OUTPUT, IF/ELSE, FOR, WHILE)
- Variable trace table
- လေ့ကျင့်ရန် ကိုယ်တိုင်ရေးသားထားသော MCQ ၂၀ ခု
- Browser localStorage ဖြင့် progress သိမ်းခြင်း
- Responsive UI / Dark theme
- Spring Boot 3 + Java 17 static hosting

## Local run
လိုအပ်ချက်: Java 17+, Maven 3.8+
```bash
mvn spring-boot:run
```
ပြီးလျှင် http://localhost:8080 ကိုဖွင့်ပါ။

## HTTPS deployment (Render)
1. ဒီ project ကို GitHub repository အသစ်ထဲ push လုပ်ပါ။
2. Render account ဖွင့်ပြီး **New > Blueprint** ကိုရွေးကာ repository ချိတ်ပါ။
3. Repository ရှိ `render.yaml` နှင့် `Dockerfile` ကို Render ကဖတ်ပြီး deploy လုပ်ပါ။
4. Deploy အောင်မြင်လျှင် Render က `https://<service-name>.onrender.com` ပေးပါမည်။ TLS/HTTPS ကို Render က အလိုအလျောက် စီမံပေးသည်။
5. ကိုယ်ပိုင် domain ချိတ်လိုပါက Render Dashboard > Settings > Custom Domains မှာထည့်ပြီး DNS record ကို ပြင်ဆင်ပါ။ Certificate ရရှိပြီးမှ HTTPS အသုံးပြုပါ။

## သတိပြုရန်
- လက်ရှိ version သည် prototype ဖြစ်ပြီး Pseudocode interpreter သည် အခြေခံ syntax များကိုသာ ပံ့ပိုးသည်။ ITPEC မေးခွန်းအားလုံး၏ pseudocode dialect ကို မပံ့ပိုးသေးပါ။
- Browser interpreter သည် user code ကို browser ထဲတွင်သာ လုပ်ဆောင်သည်။ Server-side arbitrary Java execution မရှိပါ။
- Exam ထဲရှိ MCQ ၂၀ ခုသည် လေ့ကျင့်ရန် ကိုယ်တိုင်ရေးသားထားသော မေးခွန်းများဖြစ်ပြီး official ITPEC past questions မဟုတ်ပါ။
- Progress သည် လက်ရှိ browser/device ၏ localStorage ထဲတွင်သာ သိမ်းသည်။ Account/cloud sync မပါသေးပါ။
- Production မတင်မီ ITPEC FE official syllabus နှင့် pseudocode specification တို့နှင့်အညီ lesson/question bank ကို စိစစ်တိုးချဲ့ရန်လိုသည်။

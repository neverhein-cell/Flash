# Flash Store — GitHub Pages

Flash Store ကို GitHub Pages ပေါ်တင်ပြီး Admin ကနေ ဆက်ထိန်းချုပ်နိုင်တဲ့ package ပါ။
Admin က website ထဲမှာပဲ ပါတယ်။ User ဘက်မှာ Admin button/link မပေါ်ပါဘူး။
Admin ကို ကိုယ်တိုင် ဒီ address နဲ့ ဝင်ရပါမယ်:

```text
https://YOUR-USERNAME.github.io/YOUR-REPO/#/admin
```

## ၁။ GitHub repo ဆောက်ပြီး file တင်ပါ

1. GitHub မှာ repository အသစ်ဆောက်ပါ။ နာမည်ဥပမာ `flash-store`။
2. Repository ကို **Public** ထားပါ။ GitHub Pages free သုံးဖို့နဲ့ user တွေ download လုပ်နိုင်ဖို့ လိုပါတယ်။
3. ဒီ package ထဲက file တွေကို repo ရဲ့ အပေါ်ဆုံး (root) မှာ တင်ပါ:
   - `index.html`
   - `data/catalog.json`
   - `README.md`
   - `.nojekyll`
4. `data` folder ကို folder အတိုင်း တင်ပါ။ `catalog.json` ကို root ထဲ မရွှေ့ပါနဲ့။

## ၂။ GitHub Pages ဖွင့်ပါ

1. Repo ထဲက **Settings** ကိုသွားပါ။
2. ဘယ်ဘက်က **Pages** ကိုရွေးပါ။
3. **Build and deployment → Source** မှာ **Deploy from a branch** ရွေးပါ။
4. Branch: **main**၊ Folder: **/ (root)** ရွေးပြီး **Save** နှိပ်ပါ။
5. တစ်မိနစ်လောက်စောင့်ပြီးရင် Pages က website link ပေးပါမယ်။

## ၃။ Admin password သတ်မှတ်ပါ

1. `https://YOUR-USERNAME.github.io/YOUR-REPO/#/admin` ကို ပထမဆုံးဖွင့်ရင် Admin password အသစ် သတ်မှတ်ခိုင်းပါမယ်။ Password နဲ့ Confirm password နှစ်ခုလုံး တူအောင်ထည့်ပါ (အနည်းဆုံး ၆ လုံး)။
2. နောက်တစ်ခါ Admin ဝင်ရင် အဲဒီ password နဲ့ unlock လုပ်ရပါမယ်။ မှားထည့်တာ ၅ ခါဆက်တိုက်ဖြစ်ရင် ၃၀ စက္ကန့် ခဏပိတ်ထားပါမယ်။
3. Admin ထဲမှာ **Lock Admin** နှိပ်ရင် ချက်ချင်း ပြန်ပိတ်ပြီး token session ကိုလည်း ဖျက်ပေးပါတယ်။ **Admin password (this browser)** အပိုင်းကနေ password ပြောင်းလို့လည်း ရပါတယ်။

> **ဒီ password က ဒီ browser/device အတွက်ပဲ local lock ပါ။** Password ကိုယ်တိုင်ကို မသိမ်းပါဘူး — salted hash ပဲ ဒီ browser ထဲမှာ သိမ်းပြီး GitHub repo/catalog ထဲ commit မလုပ်ပါဘူး၊ ဘယ်ကိုမှလည်း မပို့ပါဘူး။
> Repo ကို တကယ်ကာကွယ်တာက GitHub token ပါ။ Token ကို လျှို့ဝှက်ထားပါ။
> Password မေ့သွားရင် ဒီ website ရဲ့ browser site data ကို ရှင်းလိုက်ရင် local lock reset ဖြစ်ပြီး password အသစ် ပြန်သတ်မှတ်နိုင်ပါတယ်။ Token မရှိရင် repo ကို ဘယ်သူမှ ပြင်လို့မရပါဘူး။

## ၄။ Admin token ဆောက်ပါ (အရေးကြီး)

Admin က GitHub repo ထဲက `data/catalog.json` ကို ပြင်ဖို့နဲ့ APK/EXE/ZIP upload လုပ်ဖို့ token လိုပါတယ်။

1. GitHub မှာ profile ပုံ → **Settings** → **Developer settings** → **Personal access tokens** → **Fine-grained tokens** → **Generate new token**။
2. Token name: `Flash Store Admin` လို့ပေးပါ။
3. Expiration: ကိုယ်အဆင်ပြေတဲ့ရက် ရွေးပါ။ သက်တမ်းကုန်ရင် token အသစ်ဆောက်ပြီး Admin မှာ ပြန်ထည့်ရပါမယ်။
4. **Repository access**: **Only select repositories** ရွေးပြီး Flash Store repo တစ်ခုတည်းကိုပဲ ရွေးပါ။
5. **Permissions → Repository permissions → Contents**: **Read and write** ပေးပါ။
   - ဒီ permission တစ်ခုတည်းနဲ့ catalog save လုပ်တာ၊ icon/screenshot upload လုပ်တာ၊ Release asset (APK/EXE/ZIP) upload လုပ်တာ အကုန်ရပါတယ်။
6. **Generate token** နှိပ်ပြီး token ကို copy ယူပါ။

> **Token ကို ဘယ်သူ့ကိုမှ မပေးပါနဲ့။ Repo ထဲ commit မလုပ်ပါနဲ့။ Chat ထဲ မပို့ပါနဲ့။**
> Admin မှာ token ကို browser ရဲ့ sessionStorage ထဲမှာပဲ သိမ်းပါတယ်။ Tab ပိတ်ရင် ပျောက်ပါတယ်။ Disconnect နှိပ်ရင်လည်း ချက်ချင်းဖျက်ပါတယ်။

## ၅။ Admin ဝင်ပြီး ထိန်းချုပ်ပါ

1. `https://YOUR-USERNAME.github.io/YOUR-REPO/#/admin` ကိုဖွင့်ပြီး Admin password နဲ့ unlock လုပ်ပါ။
2. GitHub owner (username), repo နာမည်, branch (`main`), token ထည့်ပြီး **Connect** နှိပ်ပါ။
3. Entry ထည့်/ပြင်/ဖျက်ပါ။
4. **Save catalog to GitHub** နှိပ်မှ GitHub ပေါ် တကယ် save ဖြစ်ပါတယ်။
5. Save ပြီးရင် GitHub Pages update ဖြစ်ဖို့ **၁ မိနစ်လောက်** စောင့်ရနိုင်ပါတယ်။ ပြီးမှ website ကို refresh လုပ်ကြည့်ပါ။

## ၆။ ပထမဆုံး entry တင်ပါ

Catalog က အလွတ်နဲ့ စပါတယ်။ Storefront မှာ Apps / Games / VPN shelf တွေက “Coming soon” လို့ ပြနေပါမယ်။

1. Admin မှာ **Add entry** နှိပ်ပြီး နာမည်၊ category (Apps/Games/VPN) နဲ့ အချက်အလက်တွေ ဖြည့်ပါ။
2. Android အတွက်ဆို **Upload APK**၊ Windows အတွက်ဆို **Upload EXE/ZIP** နဲ့ file ကို တိုက်ရိုက် ရွေးတင်ပါ။
   - File က GitHub Release (`flash-store-files`) ထဲ asset အဖြစ် တက်သွားပြီး download link အလိုအလျောက် ဖြည့်ပေးပါမယ်။
   - ဒါမှမဟုတ် download link ကို ကိုယ်တိုင် paste လုပ်လို့လည်း ရပါတယ်။
3. **Save catalog to GitHub** နှိပ်ပါ။
4. ၁ မိနစ်လောက်စောင့်ပြီး storefront မှာ Download ရမရ စစ်ပါ။

APK/EXE/ZIP အသစ်တွေကိုလည်း ဒီနည်းအတိုင်းပဲ Admin ကနေ တိုက်ရိုက် upload လုပ်နိုင်ပါတယ်။
Icon/screenshot ပုံတွေက repo ထဲက `assets/uploads/` folder ထဲ တက်သွားပါမယ်။

## မှတ်ချက်များ

- Storefront က English only ပါ။ Apps / Games / VPN, Android·APK / Windows·EXE toggle ပါပါတယ်။
- ရောင်းတာမဟုတ်ပါ။ Free download only ပါ။ Cart/checkout/payment မပါပါ။
- User တွေဆီက personal details တောင်းတဲ့ form မပါပါ။
- ကိုယ်ပိုင် ဒါမှမဟုတ် ခွင့်ပြုချက်ရှိတဲ့ app/game/file တွေကိုပဲ တင်ပါ။
- GitHub Release asset တစ်ခုကို 2 GB အထိ တင်နိုင်ပါတယ်။ ဒီ Admin က 200 MB နဲ့အထက် file တွေကိုလည်း လက်ခံပါတယ်။
- Catalog ကို တခြားနေရာက ပြင်ထားမိရင် Save လုပ်တဲ့အခါ conflict message ပေါ်နိုင်ပါတယ်။ အဲဒီအခါ **Reload from GitHub** နှိပ်ပြီး ပြန်စစ်ပါ။

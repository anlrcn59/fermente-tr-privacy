# FERMENTE TR — KİTAPTAN İLGİLİ BÖLÜMLER
# Kaynak: Sıfırdan AI App Geliştir & Sat
# Bu dosya Claude Code referansı için hazırlanmıştır.


============================================================
## SUPABASE AUTH & APPLE SIGN-IN
============================================================

});
},
},
}
);
}

322

Sifirdan AI App Gelistir & Sat — sakevoid & vibeeval

10.2 Supabase Auth
Desteklenen Yöntemler
Yöntem

Açıklama

Ne Zaman Kullan

Email/Password

Klasik e-posta + şifre

Her zaman (temel)

Google OAuth

“Google ile giriş yap”

Web + Mobil

Apple Sign-In

“Apple ile giriş yap”

iOS app (App Store zorunlu)

Magic Link

E-postaya gelen link ile

Şifresiz deneyim

giriş
Phone OTP

SMS ile doğrulama

Telefon numarası gerekliyse

GitHub OAuth

Developer-hedefli

Geliştirici araçları

app’ler

Email/Password — Tam Kod Örneği
Kayıt (Sign Up):

323

Sifirdan AI App Gelistir & Sat — sakevoid & vibeeval

// Yeni kullanıcı kaydı
import { createClient } from '@/lib/supabase/client';

async function signUp(email: string, password: string, fullName: string) {
const supabase = createClient();

const { data, error } = await supabase.auth.signUp({
email,
password,
options: {
data: {
full_name: fullName,
avatar_url: null,
},
emailRedirectTo: `${window.location.origin}/auth/callback`,
},
});

if (error) {
if (error.message.includes('already registered')) {
throw new Error('Bu e-posta adresi zaten kayıtlı.');
}
throw new Error('Kayıt sırasında bir hata oluştu. Lütfen tekrar dene.');
}

return data.user;
}

Giriş (Sign In):

324

Sifirdan AI App Gelistir & Sat — sakevoid & vibeeval

async function signIn(email: string, password: string) {
const supabase = createClient();

const { data, error } = await supabase.auth.signInWithPassword({
email,
password,
});

if (error) {
if (error.message.includes('Invalid login credentials')) {
throw new Error('E-posta veya şifre hatalı.');
}
throw new Error('Giriş sırasında bir hata oluştu.');
}

return data;
}

Çıkış (Sign Out):

async function signOut() {
const supabase = createClient();
const { error } = await supabase.auth.signOut();
if (error) throw new Error('Çıkış yapılamadı.');
}

Session Kontrolü:

325

Sifirdan AI App Gelistir & Sat — sakevoid & vibeeval

async function getSession() {
const supabase = createClient();

const { data: { session }, error } = await supabase.auth.getSession();

if (error || !session) {
return null; // Kullanıcı giriş yapmamış
}

return session;
}

// Kullanıcı bilgisi almak
async function getCurrentUser() {
const supabase = createClient();

const { data: { user }, error } = await supabase.auth.getUser();

return user; // null ise giriş yapmamış
}

Google OAuth
1. Google Cloud Console’da OAuth client oluştur: - console.cloud.google.com → APIs &
Services → Credentials - OAuth 2.0 Client ID oluştur - Authorized redirect URI: https://
xyzabc123.supabase.co/auth/v1/callback

2. Supabase Dashboard’da Google provider’ı etkinleştir: - Authentication → Providers →
Google → Enable - Client ID ve Client Secret’ı yapıştır
3. Frontend kodu:

326

Sifirdan AI App Gelistir & Sat — sakevoid & vibeeval

async function signInWithGoogle() {
const supabase = createClient();

const { data, error } = await supabase.auth.signInWithOAuth({
provider: 'google',
options: {
redirectTo: `${window.location.origin}/auth/callback`,
queryParams: {
access_type: 'offline',
prompt: 'consent',
},
},
});

if (error) throw new Error('Google ile giriş başarısız.');
}

4. Auth callback route (Next.js):

// app/auth/callback/route.ts
import { createServerSupabase } from '@/lib/supabase/server';
import { NextResponse } from 'next/server';

export async function GET(request: Request) {
const { searchParams, origin } = new URL(request.url);
const code = searchParams.get('code');

if (code) {
const supabase = await createServerSupabase();
const { error } = await supabase.auth.exchangeCodeForSession(code);

if (!error) {
return NextResponse.redirect(`${origin}/dashboard`);
}
}

return NextResponse.redirect(`${origin}/login?error=auth_failed`);
}

327

Sifirdan AI App Gelistir & Sat — sakevoid & vibeeval

Apple Sign-In
App Store’da yayınlanan iOS uygulamalar için Apple Sign-In sunmak zorunlu (Apple kuralı).
Supabase’de kurulumu:
1. Apple Developer Account → Certificates → Sign in with Apple → Configure
2. Supabase Dashboard → Authentication → Providers → Apple → Enable
3. Service ID, Team ID, Key ID ve Private Key’i gir

async function signInWithApple() {
const supabase = createClient();

const { data, error } = await supabase.auth.signInWithOAuth({
provider: 'apple',
options: {
redirectTo: `${window.location.origin}/auth/callback`,
},
});

if (error) throw new Error('Apple ile giriş başarısız.');
}

PRO TIP: Auth UI Kütüphanesi
Login/Signup formunu sıfırdan yazmak istemiyorsan @supabase/auth-ui-react paketini
kullan. Hazır form bileşenleri gelir, tema özelleştirilebilir, tüm auth yöntemlerini destekler. 5
dakikada çalışan bir auth sayfan olur.

10.3 Supabase Database (PostgreSQL)
Tablo Oluşturma
Dashboard ile (GUI): Table Editor → New Table → Sütunları tanımla → Save
SQL ile (tavsiye edilen):

328

Sifirdan AI App Gelistir & Sat — sakevoid & vibeeval

-- users tablosu (auth.users ile ilişkili profil)
CREATE TABLE public.profiles (
id UUID REFERENCES auth.users(id) ON DELETE CASCADE PRIMARY KEY,
full_name TEXT,
avatar_url TEXT,
credits INTEGER DEFAULT 10,
plan TEXT DEFAULT 'free' CHECK (plan IN ('free', 'pro', 'enterprise')),
created_at TIMESTAMPTZ DEFAULT NOW(),
updated_at TIMESTAMPTZ DEFAULT NOW()
);

-- Yeni kullanıcı kaydolduğunda otomatik profil oluştur
CREATE OR REPLACE FUNCTION public.handle_new_user()
RETURNS TRIGGER AS $$
BEGIN
INSERT INTO public.profiles (id, full_name, avatar_url)
VALUES (
NEW.id,
NEW.raw_user_meta_data->>'full_name',
NEW.raw_user_meta_data->>'avatar_url'
);
RETURN NEW;
END;
$$ LANGUAGE plpgsql SECURITY DEFINER;

CREATE TRIGGER on_auth_user_created
AFTER INSERT ON auth.users
FOR EACH ROW EXECUTE FUNCTION public.handle_new_user();

329

Sifirdan AI App Gelistir & Sat — sakevoid & vibeeval

-- skin_analyses tablosu (cilt analizi app örneği)
CREATE TABLE public.skin_analyses (
id UUID DEFAULT gen_random_uuid() PRIMARY KEY,
user_id UUID REFERENCES public.profiles(id) ON DELETE CASCADE NOT NULL,
image_url TEXT NOT NULL,
analysis_result JSONB NOT NULL,
skin_type TEXT,
skin_score INTEGER CHECK (skin_score BETWEEN 0 AND 100),
recommendations TEXT[],
created_at TIMESTAMPTZ DEFAULT NOW()
);

-- Performans için index
CREATE INDEX idx_skin_analyses_user_id ON public.skin_analyses(user_id);
CREATE INDEX idx_skin_analyses_created_at ON public.skin_analyses(created_at
DESC);

CRUD İşlemleri — JavaScript Client ile
SELECT (Veri Okuma):

330

Sifirdan AI App Gelistir & Sat — sakevoid & vibeeval

const supabase = createClient();


============================================================
## ROW LEVEL SECURITY (RLS)
============================================================


async function processProductImage(imageBuffer) {
const steps = {};
const startTime = Date.now();

// Adım 1: Validate ve Optimize
const optimized = await optimizeImage(imageBuffer);
steps.optimize = { duration: Date.now() - startTime };

// Adım 2: AI ile ürün bilgisi çıkar
const productInfo = await analyzeWithAI(optimized, 'product');
steps.analyze = { duration: Date.now() - startTime, tokens:
productInfo._tokens };

// Adım 3: Arka planı kaldır (e-ticaret için beyaz arka plan)
const noBgImage = await removeBackground(optimized);
steps.removeBg = { duration: Date.now() - startTime };

// Adım 4: Farklı boyutlarda versiyonlar oluştur
const variants = await generateVariants(noBgImage, [
{ name: 'thumbnail', width: 150, height: 150 },
{ name: 'listing', width: 400, height: 400 },
{ name: 'detail', width: 800, height: 800 },
{ name: 'zoom', width: 1200, height: 1200 }
]);
steps.variants = { duration: Date.now() - startTime, count: variants.length };

// Adım 5: CDN'e yükle
const urls = await uploadToCDN(variants);
steps.upload = { duration: Date.now() - startTime };

const totalDuration = Date.now() - startTime;

return {
product_info: productInfo,
images: urls,
processing: {
total_ms: totalDuration,
steps,
estimated_cost: '$0.15' // ~$0.002 analiz + ~$0.10 bg kaldır + CDN ücretsiz
}
};
}

225

Sifirdan AI App Gelistir & Sat — sakevoid & vibeeval

async function generateVariants(imageBuffer, sizes) {
return Promise.all(sizes.map(async (size) => {
const resized = await sharp(imageBuffer)
.resize(size.width, size.height, { fit: 'contain', background: '#FFFFFF' })
.webp({ quality: 90 })
.toBuffer();

return { name: size.name, buffer: resized, size: resized.length };
}));
}

Bu pipeline’ın maliyeti: - AI analiz (GPT-4o-mini, low): ~$0.0002 - Arka plan kaldırma
(Remove.bg): ~$0.10 - Resize (Sharp, local): $0 - CDN upload (Cloudinary ücretsiz tier): $0 Toplam: ~$0.10/ürün
1000 ürün fotoğrafı işlesen: ~$100. E-ticaret için gayet makul.

Görsel AI’da Etik Kurallar
Görsel AI Kullanırken Dikkat Etmen Gereken Etik Kurallar:
1. Deepfake yaratma — Gerçek kişilerin yüzlerini izinsiz kullanma, manipüle etme
2. Telif hakkı — AI ile oluşturulan görsellerin telif durumu hala tartışmalı; ticari
kullanımda dikkatli ol
3. Kişi görselleri — KVKK/GDPR kapsamında kişisel veri; rıza olmadan işleme
4. Yanıltıcı içerik — AI tarafından üretilen görselleri gerçekmiş gibi sunma
5. Bias (önyargı) — Vision API’leri yanlış cilt tonu, yaş veya cinsiyet tahmini yapabilir;
sonuçları kesin bilgi olarak sunma
6. Çocuk güvenliği — Çocuk içeren görsellerde ekstra dikkat; uygunsuz analiz veya
üretim yapma
7. Medikal analiz — AI cilt/sağlık analizi referans amaçlıdır, tıbbi teşhis yerine geçmez;
bu uyarıyı kullanıcıya göster

226

Sifirdan AI App Gelistir & Sat — sakevoid & vibeeval

Bölüm Özeti
Konu

Anahtar Çıkarım

Vision API

Fotoğraf gönder, analiz al — GPT-4o, Claude, Gemini

Görsel üretme

DALL-E 3 (kolay), Flux (kontrollü), Fal.ai (ucuz)

ComfyUI + LoRA

Kendi stilini oluştur, en ucuz görsel üretimi

Düzenleme

Remove.bg, Clipdrop, Cloudinary, PhotoRoom

Pipeline

7 adım: upload → validate → resize → AI → parse → enrich → göster

Prompt yazma

Konu + ortam + stil + aydınlatma + teknik = iyi görsel

Asenkron

Queue ile arka planda işle, kullanıcı bekletme

Maliyet

Resize + low detail + cache = 10x tasarruf

227

Sifirdan AI App Gelistir & Sat — sakevoid & vibeeval

Şimdi Sen Dene
Görev: Bir fotoğraf analiz app’i yap — fotoğraf yükle, GPT-4o Vision ile analiz et, sonucu
göster.
Adımlar:
1. Yeni bir Node.js projesi oluştur
2. Gerekli paketleri kur: npm install openai sharp express multer dotenv
3. .env dosyasına OPENAI_API_KEY ekle
4. Express sunucusu kur (port 3000)
5. /api/analyze POST endpoint’i oluştur
6. Şu pipeline’ı implement et:
◦ Fotoğraf upload (multer)
◦ Boyut kontrolü (max 10MB)
◦ Resize (1024×1024 max, sharp ile)
◦ GPT-4o-mini Vision’a gönder ( detail: "low" )
◦ Sonucu JSON olarak döndür
7. Postman ile test et (bir yemek fotoğrafı gönder)
Bonus görevler: - Cache ekle (aynı fotoğrafı tekrar gönderince API’ye gitmesin) - Hata
handling ekle (büyük dosya, yanlış format, API hatası) - detail: "low" ve detail:
"high"

ile aynı fotoğrafı dene, farkı gözlemle - Maliyet logla (her istekte kaç token

harcandığını göster)
Beklenen sonuç: Bir fotoğraf gönderdiğinde AI’dan anlamlı bir analiz alacak ve uçtan uca
pipeline’ı çalıştırmış olacaksın.
Ekstra Görev — Çoklu Görsel Karşılaştırma:
3 farklı yemek fotoğrafı gönder ve şu tabloyu doldur:

228

============================================================
## PUSH NOTIFICATIONS
============================================================

571

Sifirdan AI App Gelistir & Sat — sakevoid & vibeeval

// app/login/page.tsx
import { signIn } from "@/auth";

export default function LoginPage() {
return (
<div className="flex min-h-screen items-center justify-center">
<div className="w-full max-w-sm space-y-4">
<h1 className="text-2xl font-bold text-center">Giriş Yap</h1>
<p className="text-gray-600 text-center">
AI Asistan'ı kullanmaya başla
</p>

<form
action={async () => {
"use server";
await signIn("google", { redirectTo: "/dashboard" });
}}
>
<button
type="submit"
className="w-full flex items-center justify-center gap-2 px-4 py-3
border rounded-lg hover:bg-gray-50"
>
Google ile Giriş Yap
</button>
</form>

<form
action={async () => {
"use server";
await signIn("github", { redirectTo: "/dashboard" });
}}
>
<button
type="submit"
className="w-full flex items-center justify-center gap-2 px-4 py-3 bggray-900 text-white rounded-lg hover:bg-gray-800"
>
GitHub ile Giriş Yap
</button>
</form>

572

Sifirdan AI App Gelistir & Sat — sakevoid & vibeeval

</div>
</div>
);
}

Auth.js vs Supabase Auth Karşılaştırma
Özellik

Auth.js (NextAuth)

Supabase Auth

Kurulum

Orta

Kolay

80+ (Google, GitHub, Discord…)

20+

Email/Password

Credentials provider ile

Dahili

Magic Link

Email provider ile

Dahili

Veritabanı

Adapter gerekir

Dahili (PostgreSQL)

Yok (kendi yaz)

Dahili (RLS)

Dashboard

Yok

Tam dashboard

Fiyat

Ücretsiz (açık kaynak)

Ücretsiz (50K MAU’ya kadar)

En İyi Senaryo

Next.js-only projeler

Full-stack Supabase projeleri

Zorluğu
OAuth
Sağlayıcıları

Row

Level

Security

PRO TIP: Eğer backend’in Supabase ise, Supabase Auth kullan — RLS ile birebir
entegre. Eğer farklı backend’ler kullanıyorsan veya sadece Next.js ile çalışıyorsan,
Auth.js daha esnek.

19.6 Vercel Deploy
Vercel, Next.js’in yaratıcısı olan şirket. Doğal olarak Next.js için en optimize deploy platformu.
Ama sadece kolay deploy değil — preview deployment, edge network, analytics gibi özellikler
de sunuyor.

573

Sifirdan AI App Gelistir & Sat — sakevoid & vibeeval

Git Push → Otomatik Deploy
# 1. Vercel CLI kur
npm install -g vercel

# 2. Projeyi bağla
vercel

# 3. Bu kadar. Artık her git push otomatik deploy.
git add -A
git commit -m "feat: ilk deploy"
git push origin main

Vercel, GitHub/GitLab/Bitbucket repo’nla entegre çalışır.

main

branch’e push yaptığında

production deploy, herhangi bir PR açtığında preview deploy otomatik tetiklenir.

Environment Variables
# Vercel Dashboard'dan ekle veya CLI ile:
vercel env add OPENAI_API_KEY production
vercel env add NEXTAUTH_SECRET production
vercel env add GOOGLE_CLIENT_ID production

Ortam

Ne Zaman?

Production

main branch deploy’u

Preview

PR ve diğer branch deploy’ları

Development

vercel dev komutu (lokal)

DİKKAT: Environment variable’ları asla koda yazma.

.env.local

dosyasını

.gitignore ’a ekle. Vercel Dashboard’dan veya CLI’dan ekle. Commit geçmişinde

API key sızdırmak en yaygın güvenlik hatasıdır.

Preview Deployments
Her PR’a özel bir URL oluşturulur:

574

Sifirdan AI App Gelistir & Sat — sakevoid & vibeeval

https://ai-app-git-feature-chat-ui-sakevoid.vercel.app

Bu URL’yi takım arkadaşlarınla veya müşterinle paylaşabilirsin. PR merge edilmeden canlı
ortamda test edebilirsin. QA sürecini inanılmaz hızlandırır.

Custom Domain
# Vercel Dashboard'dan veya CLI ile:
vercel domains add senin-ai-app.com

DNS ayarları: - A Record: 76.76.21.21 - CNAME: cname.vercel-dns.com
SSL sertifikası otomatik. Hiçbir şey yapman gerekmiyor.

Vercel Analytics & Speed Insights
// app/layout.tsx
import { Analytics } from "@vercel/analytics/react";
import { SpeedInsights } from "@vercel/speed-insights/next";

export default function RootLayout({ children }: { children: React.ReactNode }) {
return (
<html lang="tr">
<body>
{children}
<Analytics />
<SpeedInsights />
</body>
</html>
);
}

npm install @vercel/analytics @vercel/speed-insights

Bu iki satır eklediğinde Vercel Dashboard’da şunları görürsün: - Sayfa görüntülenme (gerçek
zamanlı) - Web Vitals (LCP, FID, CLS) - Coğrafi dağılım (kullanıcıların nereden geldiği) - En
yavaş sayfalar (optimizasyon önceliklendirmesi)

575

Sifirdan AI App Gelistir & Sat — sakevoid & vibeeval

Edge Runtime
Performans-kritik API route’larını Edge Runtime ile çalıştırabilirsin. Edge fonksiyonlar,
kullanıcıya en yakın sunucuda çalışır — gecikme dramatik düşer:

// app/api/fast-endpoint/route.ts
export const runtime = "edge"; // Bu satır yeterli

export async function GET() {
return new Response(JSON.stringify({ status: "hızlı!" }), {
headers: { "Content-Type": "application/json" },
});
}

Runtime

Soğuk Başlatma

Coğrafi Dağılım

Node.js API’leri

Node.js (varsayılan)

~250ms

Tek bölge

Tamamı

Edge

~0ms

Global (CDN)

Sınırlı alt küme

PRO TIP: Edge Runtime’ı basit işlemler için kullan: auth kontrolü, redirect, header
manipülasyonu, basit JSON cevapları. Veritabanı bağlantısı veya dosya sistemi
erişimi gerektiren işler için Node.js runtime’ını kullan.

Vercel Fiyatlandırma (Mart 2025)
Plan

Fiyat

Bandwidth

Serverless

Neler Dahil?

Hobby

$0/ay

100GB

100GB-saat

1 kişi, kişisel projeler

Pro

$20/ay

1TB

1000GB-saat

Takım, analytics, preview

Enterprise

Özel

Sınırsız

Sınırsız

SLA, destek, SSO

MALİYET: Hobby planı ile başla. Aylık 100K sayfa görüntülemeye kadar ücretsiz. Bu,
çoğu side project ve MVP için fazlasıyla yeterli.

576

Sifirdan AI App Gelistir & Sat — sakevoid & vibeeval

19.7 Tailwind CSS + shadcn/ui
Bir AI app’in güzel görünmesi lazım. Kullanıcı ilk 3 saniyede karar veriyor: “Bu güvenilir mi?”
Profesyonel bir UI, güven oluşturur. Tailwind CSS + shadcn/ui kombinasyonu, minimum eforla
maksimum profesyonellik sunar.

Tailwind CSS Nedir?
Tailwind, utility-first CSS framework’ü. Her CSS özelliğini bir class olarak yazarsın. Ayrı CSS
dosyası yok, class ismi icat etmek yok:

// Geleneksel CSS yaklaşımı
<div className="card">
<h2 className="card-title">Başlık</h2>
<p className="card-description">Açıklama</p>
</div>

// Tailwind yaklaşımı — doğrudan HTML'de
<div className="rounded-xl border bg-white p-6 shadow-sm">
<h2 className="text-xl font-bold text-gray-900">Başlık</h2>
<p className="text-sm text-gray-600 mt-2">Açıklama</p>
</div>

577

Sifirdan AI App Gelistir & Sat — sakevoid & vibeeval

Temel Utility Class’lar Cheat Sheet
Kategori

Class Örnekleri

Ne Yapar?

Spacing

p-4 , px-6 , mt-2 , mb-8 , gap-4

Padding, margin, gap

Boyut

w-full ,

max-w-3xl ,

Genişlik, yükseklik

font-bold ,

Font boyutu, ağırlık, renk

h-screen ,

min-h-[400px]

Yazı

text-sm ,

text-xl ,

text-gray-600

Flex

flex ,

items-center ,

justify-

Flexbox layout

between , flex-col

Grid

grid , grid-cols-3 , col-span-2

Grid layout


============================================================
## REVENUECAT ENTEGRASYONU
============================================================

öğreneceksin. RevenueCat, Stripe, Iyzico entegrasyonlarını yapacak, break-even noktanı
hesaplayacak ve 3 senaryo gelir tahmini oluşturacaksın.
• RevenueCat ile mobil ödeme entegrasyonunu kodlayacaksın
• Stripe ile web ödeme sistemini kuracaksın
• Türkiye için Iyzico/PayTR entegrasyonunu yapacaksın
• 6 maliyet optimizasyon stratejisini uygulayacaksın

669

Sifirdan AI App Gelistir & Sat — sakevoid & vibeeval

• Break-even analizini ve 3 senaryo gelir tahminini oluşturacaksın
• Temel SaaS metriklerini anlayacak ve takip edeceksin

Monetizasyon modelin ne olursa olsun, sonuçta bir ödeme altyapısına ihtiyacın var. Bu bölümde
mobil (RevenueCat), web (Stripe) ve Türkiye’ye özel (Iyzico/PayTR) ödeme sistemlerini gerçek
kod örnekleriyle entegre edeceğiz. Ardından maliyet optimizasyonu, break-even analizi ve gelir
tahminlerine geçeceğiz.

24.1 RevenueCat (Mobil Ödeme)
RevenueCat Nedir?
RevenueCat, iOS ve Android’deki in-app purchase (IAP) sistemini yöneten bir katman. Apple’ın
StoreKit’i ve Google’ın BillingClient’ı doğrudan kullanmak karmaşık ve hata yapmaya açık —
RevenueCat bunu sadeleştiriyor.
Neden direkt StoreKit/BillingClient yerine RevenueCat?
Kriter

Direkt StoreKit/BillingClient

RevenueCat

Çapraz

Her biri ayrı kod

Tek SDK, iOS + Android

Analytics

Manuel takip

Otomatik dashboard

A/B testing

Yok (kendin yap)

Offering’ler ile yerleşik

Webhook

Manuel implementasyon

Hazır webhook’lar

Subscription

Complex state management

customerInfo.entitlements

Manuel handle

Otomatik

2-4 hafta

2-3 gün

Ücretsiz

$0 (ilk $2.5K MRR), sonra %1

platform

durumu
Restore
purchases
Geliştirme
süresi
Fiyat

670

Sifirdan AI App Gelistir & Sat — sakevoid & vibeeval

RevenueCat Fiyatlandırması
RevenueCat’in en güzel yanı: aylık $2,500 MRR’ye kadar tamamen ücretsiz. Bu, çoğu
indie developer için uzun süre yeterli. $2.5K MRR üzerinde %1 komisyon alıyor —
Stripe’ın %2.9’una kıyasla çok düşük. Ayrıca Apple/Google’ın kendi komisyonunun
(%15-30) üstüne değil, RevenueCat sadece kendi hizmet bedelini alıyor.

Kurulum: Expo + RevenueCat SDK
1. RevenueCat hesabı oluştur ve proje ayarla:
RevenueCat dashboard’da (app.revenuecat.com): - Yeni proje oluştur - iOS için App Store
Connect API key’i ekle - Android için Google Play Service Account JSON’ı ekle - API key’lerini
al (public key — app’te kullanılır)
2. SDK’yı kur:

npx expo install react-native-purchases

3. App.tsx’te RevenueCat’i başlat:

671

Sifirdan AI App Gelistir & Sat — sakevoid & vibeeval

// src/providers/RevenueCatProvider.tsx
import React, { createContext, useContext, useEffect, useState } from 'react';
import Purchases, {
CustomerInfo,
PurchasesOffering,
PurchasesPackage,
} from 'react-native-purchases';
import { Platform } from 'react-native';

// RevenueCat API key'leri (.env'den al)
const API_KEYS = {
ios: process.env.EXPO_PUBLIC_RC_IOS_KEY!,
android: process.env.EXPO_PUBLIC_RC_ANDROID_KEY!,
};

interface RevenueCatContextType {
isProUser: boolean;
currentOffering: PurchasesOffering | null;
customerInfo: CustomerInfo | null;
purchasePackage: (pkg: PurchasesPackage) => Promise<boolean>;
restorePurchases: () => Promise<boolean>;
loading: boolean;
}

const RevenueCatContext = createContext<RevenueCatContextType>(
{} as RevenueCatContextType
);

export function RevenueCatProvider({ children }: { children: React.ReactNode }) {
const [isProUser, setIsProUser] = useState(false);
const [currentOffering, setCurrentOffering] =
useState<PurchasesOffering | null>(null);
const [customerInfo, setCustomerInfo] = useState<CustomerInfo | null>(null);
const [loading, setLoading] = useState(true);

useEffect(() => {
async function init() {
try {
// RevenueCat'i başlat
const apiKey = Platform.OS === 'ios'
? API_KEYS.ios

672

Sifirdan AI App Gelistir & Sat — sakevoid & vibeeval

: API_KEYS.android;

Purchases.configure({ apiKey });

// Mevcut kullanıcı bilgisini al
const info = await Purchases.getCustomerInfo();
setCustomerInfo(info);

// "pro" entitlement'ı var mı kontrol et
const isPro =
info.entitlements.active['pro'] !== undefined;
setIsProUser(isPro);

// Offering'leri al (fiyat paketleri)
const offerings = await Purchases.getOfferings();
if (offerings.current) {
setCurrentOffering(offerings.current);
}
} catch (error) {
console.error('RevenueCat init error:', error);
} finally {
setLoading(false);
}
}

init();

// Subscription değişikliklerini dinle
Purchases.addCustomerInfoUpdateListener((info) => {
setCustomerInfo(info);
setIsProUser(info.entitlements.active['pro'] !== undefined);
});
}, []);

// Paket satın al
async function purchasePackage(pkg: PurchasesPackage): Promise<boolean> {
try {
const { customerInfo: updatedInfo } =
await Purchases.purchasePackage(pkg);
setCustomerInfo(updatedInfo);
const isPro =
updatedInfo.entitlements.active['pro'] !== undefined;

673

Sifirdan AI App Gelistir & Sat — sakevoid & vibeeval

setIsProUser(isPro);
return isPro;
} catch (error: any) {
if (error.userCancelled) {
// Kullanıcı iptal etti — normal durum
return false;
}
console.error('Purchase error:', error);
throw error;
}
}

// Eski satın almaları geri yükle
async function restorePurchases(): Promise<boolean> {
try {
const info = await Purchases.restorePurchases();
setCustomerInfo(info);
const isPro = info.entitlements.active['pro'] !== undefined;
setIsProUser(isPro);
return isPro;
} catch (error) {
console.error('Restore error:', error);
return false;
}
}

return (
<RevenueCatContext.Provider
value={{
isProUser,
currentOffering,
customerInfo,
purchasePackage,
restorePurchases,
loading,
}}
>
{children}
</RevenueCatContext.Provider>
);

674

Sifirdan AI App Gelistir & Sat — sakevoid & vibeeval

}

export const useRevenueCat = () => useContext(RevenueCatContext);

4. Paywall ekranı:

675

Sifirdan AI App Gelistir & Sat — sakevoid & vibeeval

// src/screens/PaywallScreen.tsx
import React from 'react';
import {
View,
Text,
TouchableOpacity,
ActivityIndicator,
StyleSheet,
Alert,
} from 'react-native';
import { useRevenueCat } from '../providers/RevenueCatProvider';

export function PaywallScreen() {
const {
currentOffering,
purchasePackage,
restorePurchases,
loading,
} = useRevenueCat();

if (loading) {
return <ActivityIndicator size="large" />;
}

if (!currentOffering) {
return <Text>Paketler yüklenemedi</Text>;
}

const handlePurchase = async (pkg: any) => {
try {
const success = await purchasePackage(pkg);
if (success) {
Alert.alert('Başarılı!', 'Pro\'ya hoş geldin!');
}
} catch (error) {
Alert.alert('Hata', 'Satın alma başarısız oldu.');
}
};

const handleRestore = async () => {
const success = await restorePurchases();

676

Sifirdan AI App Gelistir & Sat — sakevoid & vibeeval

if (success) {
Alert.alert('Geri yüklendi', 'Pro üyeliğin aktif!');
} else {
Alert.alert('Bulunamadı', 'Aktif abonelik bulunamadı.');
}
};

return (
<View style={styles.container}>
<Text style={styles.title}>Pro'ya Geç</Text>
<Text style={styles.subtitle}>
Sınırsız AI analiz, gelişmiş modeller ve daha fazlası
</Text>

{/* Fiyat paketleri */}
{currentOffering.availablePackages.map((pkg) => (
<TouchableOpacity
key={pkg.identifier}
style={styles.packageCard}
onPress={() => handlePurchase(pkg)}
>
<Text style={styles.packageTitle}>
{pkg.product.title}
</Text>
<Text style={styles.packagePrice}>
{pkg.product.priceString}
{pkg.packageType === 'ANNUAL' ? '/yıl' : '/ay'}
</Text>
{pkg.packageType === 'ANNUAL' && (
<View style={styles.saveBadge}>
<Text style={styles.saveText}>2 AY BEDAVA</Text>
</View>
)}
</TouchableOpacity>
))}

{/* Restore butonu (Apple zorunlu kılıyor!) */}
<TouchableOpacity
style={styles.restoreButton}
onPress={handleRestore}
>
<Text style={styles.restoreText}>

677

Sifirdan AI App Gelistir & Sat — sakevoid & vibeeval

Satın Almaları Geri Yükle
</Text>
</TouchableOpacity>
</View>
);
}

const styles = StyleSheet.create({
container: {
flex: 1,
padding: 24,
backgroundColor: '#fff',
alignItems: 'center',
},
title: {
fontSize: 28,
fontWeight: '800',
color: '#111',
marginBottom: 8,
},
subtitle: {
fontSize: 16,
color: '#666',
textAlign: 'center',
marginBottom: 32,
},
packageCard: {
width: '100%',
padding: 20,
borderRadius: 12,
borderWidth: 2,
borderColor: '#0ea5e9',
marginBottom: 12,
alignItems: 'center',
},
packageTitle: {
fontSize: 18,
fontWeight: '600',
color: '#111',
},
packagePrice: {
fontSize: 24,

678

Sifirdan AI App Gelistir & Sat — sakevoid & vibeeval

fontWeight: '800',
color: '#0ea5e9',
marginTop: 4,
},
saveBadge: {
backgroundColor: '#22c55e',
paddingHorizontal: 12,
paddingVertical: 4,
borderRadius: 20,
marginTop: 8,
},
saveText: {
color: '#fff',
fontSize: 12,
fontWeight: '700',
},
restoreButton: {
marginTop: 24,
padding: 12,
},
restoreText: {
color: '#0ea5e9',
fontSize: 14,
fontWeight: '500',
},
});

5. Feature gating (Pro kontrolü):

679

Sifirdan AI App Gelistir & Sat — sakevoid & vibeeval

// Herhangi bir ekranda Pro kontrolü
import { useRevenueCat } from '../providers/RevenueCatProvider';

function AnalysisScreen() {
const { isProUser } = useRevenueCat();
const [dailyCount, setDailyCount] = useState(0);

const handleAnalyze = async () => {
// Free kullanıcı günde 5 ile sınırlı
if (!isProUser && dailyCount >= 5) {
navigation.navigate('Paywall');
return;
}

// AI analiz yap
const result = await analyzeDocument(document);
setDailyCount((prev) => prev + 1);
};

return (
<View>
{!isProUser && (
<Text>
Bugün {dailyCount}/5 analiz kullandın
</Text>
)}
<Button title="Analiz Et" onPress={handleAnalyze} />
</View>
);
}

DİKKAT: Apple Review Kuralları
Apple, paywall ekranında şunları zorunlu kılıyor:
1. “Restore Purchases” butonu — yoksa reject edilir
2. Abonelik koşulları — otomatik yenileme bilgisi, iptal yöntemi
3. Privacy policy ve Terms of service linkleri
4. Fiyat bilgisi — lokal para birimi ile doğru fiyat (RevenueCat bunu otomatik yapar)
Bu kuralları atlama — app reject edilir ve süreç 1-2 hafta uzar.

680

Sifirdan AI App Gelistir & Sat — sakevoid & vibeeval

24.2 Stripe (Web Ödeme)
Stripe Nedir?
Stripe, web üzerinde ödeme almanın en popüler yolu. 135+ para birimi, 46+ ülke desteği.
Developer-friendly API’si ile birkaç saatte entegre edebilirsin.

Yöntem 1: Stripe Checkout Session (Redirect)
Kullanıcıyı Stripe’ın kendi ödeme sayfasına yönlendir. En kolay yöntem — güvenlik, PCI
compliance, 3D Secure hepsini Stripe halleder.

681

Sifirdan AI App Gelistir & Sat — sakevoid & vibeeval

// app/api/checkout/route.ts (Next.js API Route)
import Stripe from 'stripe';
import { NextRequest, NextResponse } from 'next/server';

const stripe = new Stripe(process.env.STRIPE_SECRET_KEY!, {
apiVersion: '2024-12-18.acacia',
});

export async function POST(req: NextRequest) {
try {
const { priceId, userId } = await req.json();

const session = await stripe.checkout.sessions.create({
mode: 'subscription',
payment_method_types: ['card'],
line_items: [
{
price: priceId, // Stripe Dashboard'da oluşturduğun fiyat ID'si
quantity: 1,
},
],
// Başarılı ödeme sonrası yönlendirme
success_url: `${process.env.NEXT_PUBLIC_APP_URL}/success?
session_id={CHECKOUT_SESSION_ID}`,
cancel_url: `${process.env.NEXT_PUBLIC_APP_URL}/pricing`,
// Kullanıcıyı Stripe müşterisiyle eşle
metadata: {
userId,
},
// Subscription ayarları
subscription_data: {
metadata: {
userId,
},
},
// Fatura adresi topla (Türkiye için gerekli)
billing_address_collection: 'required',
// Otomatik vergi hesaplama
automatic_tax: { enabled: true },
});

return NextResponse.json({ url: session.url });

682

Sifirdan AI App Gelistir & Sat — sakevoid & vibeeval

} catch (error) {
console.error('Stripe checkout error:', error);
return NextResponse.json(
{ error: 'Ödeme oturumu oluşturulamadı' },
{ status: 500 }
);
}
}

Fiyat oluşturma (Stripe Dashboard veya API):

683

Sifirdan AI App Gelistir & Sat — sakevoid & vibeeval

// scripts/create-stripe-prices.ts
// Bir kerelik çalıştır, oluşan price ID'lerini .env'ye kaydet
import Stripe from 'stripe';

const stripe = new Stripe(process.env.STRIPE_SECRET_KEY!);

async function createPrices() {
// Ürün oluştur
const product = await stripe.products.create({
name: 'AI Analiz Pro',
description: 'Sınırsız AI analiz, gelişmiş modeller',
});

// Aylık fiyat
const monthlyPrice = await stripe.prices.create({
product: product.id,
unit_amount: 999, // $9.99 (cent cinsinden)
currency: 'usd',
recurring: { interval: 'month' },
});

// Yıllık fiyat (2 ay bedava = 10 aylık fiyat)
const yearlyPrice = await stripe.prices.create({
product: product.id,
unit_amount: 9990, // $99.90 (cent cinsinden)
currency: 'usd',
recurring: { interval: 'year' },
});

console.log('Monthly Price ID:', monthlyPrice.id);
console.log('Yearly Price ID:', yearlyPrice.id);
// Bu ID'leri .env'ye kaydet:
// STRIPE_MONTHLY_PRICE_ID=price_xxx
// STRIPE_YEARLY_PRICE_ID=price_xxx
}

createPrices();

Yöntem 2: Stripe Customer Portal
Kullanıcının kendi aboneliğini yönetmesi: plan değiştirme, iptal etme, fatura bilgisi güncelleme.

684

Sifirdan AI App Gelistir & Sat — sakevoid & vibeeval

// app/api/customer-portal/route.ts
import Stripe from 'stripe';
import { NextRequest, NextResponse } from 'next/server';
import { getServerSession } from 'next-auth';

const stripe = new Stripe(process.env.STRIPE_SECRET_KEY!);

export async function POST(req: NextRequest) {
const session = await getServerSession();
if (!session?.user?.email) {
return NextResponse.json({ error: 'Unauthorized' }, { status: 401 });
}

// Kullanıcının Stripe customer ID'sini DB'den al
const user = await db.user.findUnique({
where: { email: session.user.email },
});

if (!user?.stripeCustomerId) {
return NextResponse.json(
{ error: 'Stripe müşterisi bulunamadı' },
{ status: 404 }
);
}

const portalSession = await stripe.billingPortal.sessions.create({
customer: user.stripeCustomerId,
return_url: `${process.env.NEXT_PUBLIC_APP_URL}/settings`,
});

return NextResponse.json({ url: portalSession.url });
}

Webhook’lar — En Kritik Kısım
Stripe’tan gelen olayları dinleyerek abonelik durumunu güncelle. Webhook olmadan ödeme
sistemi çalışmaz — kullanıcı ödeme yaptı ama DB’de hâlâ “free” olarak kalır.

685

Sifirdan AI App Gelistir & Sat — sakevoid & vibeeval

// app/api/webhooks/stripe/route.ts
import Stripe from 'stripe';
import { NextRequest, NextResponse } from 'next/server';
import { headers } from 'next/headers';

const stripe = new Stripe(process.env.STRIPE_SECRET_KEY!);
const webhookSecret = process.env.STRIPE_WEBHOOK_SECRET!;

export async function POST(req: NextRequest) {
const body = await req.text();
const headersList = await headers();
const signature = headersList.get('stripe-signature')!;

let event: Stripe.Event;

try {
// Webhook imzasını doğrula (güvenlik!)
event = stripe.webhooks.constructEvent(
body,
signature,
webhookSecret
);
} catch (error) {
console.error('Webhook signature verification failed');
return NextResponse.json(
{ error: 'Invalid signature' },
{ status: 400 }
);
}

switch (event.type) {
// Yeni abonelik başladı
case 'checkout.session.completed': {
const session = event.data.object as Stripe.Checkout.Session;
const userId = session.metadata?.userId;

if (userId && session.subscription) {
await db.user.update({
where: { id: userId },
data: {
stripeCustomerId: session.customer as string,

686

Sifirdan AI App Gelistir & Sat — sakevoid & vibeeval

stripeSubscriptionId: session.subscription as string,
plan: 'pro',
planExpiresAt: null, // Subscription aktif olduğu sürece
},
});
}
break;
}

// Abonelik iptal edildi
case 'customer.subscription.deleted': {
const subscription = event.data
.object as Stripe.Subscription;
const userId = subscription.metadata?.userId;

if (userId) {
await db.user.update({
where: { id: userId },
data: {
plan: 'free',
stripeSubscriptionId: null,
},
});
}
break;
}

// Ödeme başarısız (kart limiti, süresi dolmuş vs.)
case 'invoice.payment_failed': {
const invoice = event.data.object as Stripe.Invoice;
const customerId = invoice.customer as string;

// Kullanıcıya e-posta gönder:
// "Ödemen başarısız oldu, kart bilgilerini güncelle"
await sendPaymentFailedEmail(customerId);
break;
}

// Abonelik yenilendi (her ay/yıl)
case 'invoice.payment_succeeded': {
const invoice = event.data.object as Stripe.Invoice;
// Ödeme başarılı — log'a kaydet, metrik güncelle

687

Sifirdan AI App Gelistir & Sat — sakevoid & vibeeval


============================================================
## PAYWALL & FEATURE GATING
============================================================

<Button title="İzin Ver" onPress={onContinue} />
</View>
);
}

529

Sifirdan AI App Gelistir & Sat — sakevoid & vibeeval

PRO TIP: Pre-permission ekranı göster, sonra sistem izin diyaloğunu tetikle. Bu şekilde
kullanıcı neden izin istediğini anlar ve kabul oranı %40-60 artar.

Adım 4: Personalization (1-2 Soru)
Kullanıcıyı tanı. 1-2 basit soru ile deneyimi kişiselleştir.

// "Ne analiz etmek istiyorsun?" seçim ekranı
const options = [
{ id: 'food', icon: '🍔', label: 'Yemek & Kalori' },
{ id: 'fashion', icon: '👗', label: 'Kıyafet & Stil' },
{ id: 'document', icon: '📄', label: 'Belge & OCR' },
{ id: 'general', icon: '🔍', label: 'Genel Analiz' },
];

Adım 5: Freemium/Trial Prompt
Kullanıcıya ücretsiz hakkını göster. Premium’a yönlendir ama zorla satış yapma. Hard paywall
(ödeme yapmadan kullanamaz) onboarding’de çok riskli — kullanıcı henüz değeri görmeden
para istemek retention’ı öldürür.

🎁 Hoş geldin! 5 ücretsiz analiz hakkın var.
Premium ile sınırsız analiz, öncelikli işlem,
reklamsız deneyim.

[5 Ücretsiz Analiz ile Başla]

← Birincil buton

[Premium'u Keşfet]

← İkincil buton

530

Sifirdan AI App Gelistir & Sat — sakevoid & vibeeval

// components/FreemiumPrompt.tsx
import { View, Text, StyleSheet } from 'react-native';
import { Button } from '@/components/ui/Button';

interface FreemiumPromptProps {
onStartFree: () => void;
onExplorePremium: () => void;
}

export function FreemiumPrompt({ onStartFree, onExplorePremium }:
FreemiumPromptProps) {
return (
<View style={styles.container}>
<Text style={styles.emoji}>🎁</Text>
<Text style={styles.title}>Hoş geldin!</Text>
<Text style={styles.subtitle}>
Sana 5 ücretsiz analiz hakkı verdik.{'\n'}
Hemen deneye başla!
</Text>

<View style={styles.features}>
<FeatureRow icon="✅" text="5 ücretsiz AI analiz" />
<FeatureRow icon="✅" text="Tüm analiz tipleri açık" />
<FeatureRow icon="✅" text="Sonuçları kaydet ve paylaş" />
</View>

<Button title="Ücretsiz Başla" onPress={onStartFree} />
<View style={{ height: 8 }} />
<Button
title="Premium'u Keşfet"
onPress={onExplorePremium}
variant="secondary"
/>

<Text style={styles.noCreditCard}>
Kredi kartı gerekmez
</Text>
</View>
);
}

531

Sifirdan AI App Gelistir & Sat — sakevoid & vibeeval

function FeatureRow({ icon, text }: { icon: string; text: string }) {
return (
<View style={styles.featureRow}>
<Text style={styles.featureIcon}>{icon}</Text>
<Text style={styles.featureText}>{text}</Text>
</View>
);
}

const styles = StyleSheet.create({
container: { flex: 1, justifyContent: 'center', padding: 32 },
emoji: { fontSize: 48, textAlign: 'center', marginBottom: 16 },
title: { fontSize: 28, fontWeight: 'bold', textAlign: 'center', color:
'#1f2937' },
subtitle: { fontSize: 16, textAlign: 'center', color: '#6b7280', marginTop: 8,
lineHeight: 24 },
features: { marginVertical: 24 },
featureRow: { flexDirection: 'row', alignItems: 'center', marginVertical: 6 },
featureIcon: { fontSize: 18, marginRight: 12 },
featureText: { fontSize: 16, color: '#1f2937' },
noCreditCard: { fontSize: 13, color: '#9ca3af', textAlign: 'center', marginTop:
12 },
});

DİKKAT — Onboarding paywall zamanlaması:
Strateji

Dönüşüm

Risk

Hard paywall (onboarding’de)

%2-5

Çok yüksek churn,
kötü rating

Soft paywall (3-5 kullanım sonrası)

%5-10

Dengeli,

değeri

görmüş kullanıcı
Metered paywall (kredi sistemi)

%8-15

En iyi AI app’ler için

Trial (7 gün ücretsiz)

%10-20

İyi ama iptal oranı
yüksek

Tavsiye: AI app’ler için metered paywall (kredi sistemi) en iyi çalışır. Kullanıcı değeri
görür, kredisi bitince ödeme yapar.

532

Sifirdan AI App Gelistir & Sat — sakevoid & vibeeval

Adım 6: Ana Ekran
Onboarding tamamlandı. Kullanıcı ana ekrana düşer. İlk aksiyonu kolaylaştır — büyük
“Fotoğraf Çek” butonu, boş state mesajı.

// Boş state — hiç analiz yapılmamışken
function EmptyState() {
return (
<View style={styles.empty}>
<Ionicons name="camera-outline" size={80} color="#d1d5db" />
<Text style={styles.emptyTitle}>Henüz analiz yok</Text>
<Text style={styles.emptyBody}>
İlk fotoğrafını çek ve AI'ın gücünü gör!
</Text>
<Button title="📷 İlk Analizini Yap" onPress={openCamera} />
</View>
);
}

17.8 Analytics
Ölçemediğin şeyi geliştiremezsin. Analytics olmadan karanlıkta yürüyorsun — neyin çalışıp
neyin çalışmadığını bilemezsin.

Araç Seçimi
Araç

Ücretsiz Plan

Güçlü Yönü

Mixpanel

20M event/ay

Funnel,

Zayıf Yönü
cohort,

Öğrenme eğrisi

retention
PostHog

1M event/ay

Açık kaynak, session

Self-host karmaşıklığı

replay
Firebase

Sınırsız

Analytics
Amplitude

Google

entegrasyonu,

Özelleştirme sınırlı

ücretsiz
10M event/ay

Behavioral analytics

533

Fiyat

Sifirdan AI App Gelistir & Sat — sakevoid & vibeeval

Tavsiye: Başla → Firebase Analytics (ücretsiz, kolay). Büyü → Mixpanel veya PostHog
(detaylı analiz).

Hangi Event’leri Track Etmeli?

Event

Ne Zaman?

Neden Önemli?

app_open

App açıldığında

DAU, WAU, MAU hesaplama

onboarding_start

Onboarding başladığında


============================================================
## APPLE REVIEW KURALLARI
============================================================

<Button title="Analiz Et" onPress={handleAnalyze} />
</View>
);
}

DİKKAT: Apple Review Kuralları
Apple, paywall ekranında şunları zorunlu kılıyor:
1. “Restore Purchases” butonu — yoksa reject edilir
2. Abonelik koşulları — otomatik yenileme bilgisi, iptal yöntemi
3. Privacy policy ve Terms of service linkleri
4. Fiyat bilgisi — lokal para birimi ile doğru fiyat (RevenueCat bunu otomatik yapar)
Bu kuralları atlama — app reject edilir ve süreç 1-2 hafta uzar.

680

Sifirdan AI App Gelistir & Sat — sakevoid & vibeeval

24.2 Stripe (Web Ödeme)
Stripe Nedir?
Stripe, web üzerinde ödeme almanın en popüler yolu. 135+ para birimi, 46+ ülke desteği.
Developer-friendly API’si ile birkaç saatte entegre edebilirsin.

Yöntem 1: Stripe Checkout Session (Redirect)
Kullanıcıyı Stripe’ın kendi ödeme sayfasına yönlendir. En kolay yöntem — güvenlik, PCI
compliance, 3D Secure hepsini Stripe halleder.

681

Sifirdan AI App Gelistir & Sat — sakevoid & vibeeval

// app/api/checkout/route.ts (Next.js API Route)
import Stripe from 'stripe';
import { NextRequest, NextResponse } from 'next/server';

const stripe = new Stripe(process.env.STRIPE_SECRET_KEY!, {
apiVersion: '2024-12-18.acacia',
});

export async function POST(req: NextRequest) {
try {
const { priceId, userId } = await req.json();

const session = await stripe.checkout.sessions.create({
mode: 'subscription',
payment_method_types: ['card'],
line_items: [
{
price: priceId, // Stripe Dashboard'da oluşturduğun fiyat ID'si
quantity: 1,
},
],
// Başarılı ödeme sonrası yönlendirme
success_url: `${process.env.NEXT_PUBLIC_APP_URL}/success?
session_id={CHECKOUT_SESSION_ID}`,
cancel_url: `${process.env.NEXT_PUBLIC_APP_URL}/pricing`,
// Kullanıcıyı Stripe müşterisiyle eşle
metadata: {
userId,
},
// Subscription ayarları
subscription_data: {
metadata: {
userId,
},
},
// Fatura adresi topla (Türkiye için gerekli)
billing_address_collection: 'required',
// Otomatik vergi hesaplama
automatic_tax: { enabled: true },
});


============================================================
## APP STORE REVIEW & YAYINLAMA
============================================================

1. Testing Aşamaları:

513

Sifirdan AI App Gelistir & Sat — sakevoid & vibeeval

Aşama

Kime Açık?

Ne İçin?

Internal Testing

Takım (max 100)

Hızlı test, anında erişim

Closed Testing

Davetli beta tester’lar

Geniş test grubu

Open Testing

Herkes (beta etiketi)

Soft launch

Production

Herkes

Resmi yayın

PRO TIP: Doğrudan production’a gönderme. Önce internal testing ile kendin test et,
sonra closed testing ile 20-50 kişiye açıp feedback al, en son production’a çık.

1. Privacy Policy: Google Play’de de ZORUNLU.
2. Data Safety: Hangi verileri topladığını, paylaştığını, silme imkanı sunup sunmadığını beyan
et.

17.3 AI App’lere Özel Kurallar
AI app yayınlıyorsun. Normal app kurallarına ek olarak AI-spesifik kurallar var. Bunları
bilmezsen reject yersin.

Apple’ın AI Kuralları
Apple’ın App Store Review Guidelines’ında AI app’leri ilgilendiren maddeler:

514

Sifirdan AI App Gelistir & Sat — sakevoid & vibeeval

Kural
4.2

Minimum

Ne Diyor?

Ne Yapmalısın?

App sadece bir web sitesinin

AI özelliğini native component’lerle sun

Functionality

sarmalanmışı olmamalı

5.6.3 Discovery

AI-generated

Fraud

yasak

1.1

Uygunsuz içerik üretemez

review/rating

Objectionable

Sahte review yazdırma

NSFW filtre koy, content moderation
ekle

Content
5.1.1

Data

Kullanıcı verisi şeffaflığı

Fotoğrafların ne için kullanıldığını açıkla

Gizli özellik yasak

AI özelliklerini review’da göster

5.6.1 App Store

Review

Doğal review iste

Review

yasak

Collection
2.3.1

Hidden

Features
manipülasyonu

AI-generated content uyarısı: Apple, AI tarafından üretilen içeriğin kullanıcıya açıkça
belirtilmesini bekler. “Bu sonuç yapay zeka tarafından üretilmiştir” gibi bir uyarı ekle.

Google’ın AI Kuralları
Google Play’in AI politikası daha net ve daha sıkı:
Kural

Ne Diyor?

Ne Yapmalısın?

AI-Generated

AI içeriği etiketle

“AI tarafından üretilmiştir” etiketi

Deceptive AI

AI’yı aldatıcı kullanma

Deepfake, sahte kimlik üretme yasak

Restricted

AI ile yasaklı içerik üretme

NSFW, şiddet, nefret filtreleri

============================================================
## EAS BUILD & TESTFLIGHT
============================================================


Apple Developer Hesabı
Maliyet: $99/yıl (bireysel) veya $299/yıl (organizasyon)
Bireysel hesap yeterli. Organizasyon hesabı sadece şirketin varsa ve D-U-N-S numaranız varsa
gerekli.
1. developer.apple.com adresine git
2. Apple ID ile giriş yap
3. “Enroll” → Individual seç
4. $99 öde
5. 24-48 saat onay bekle

508

Sifirdan AI App Gelistir & Sat — sakevoid & vibeeval

DİKKAT: Apple Developer hesabı olmadan App Store’a hiçbir şey yayınlayamazsın.
Google Play ise $25 tek seferlik — çok daha ucuz. Bütçen kısıtlıysa önce Google
Play’de yayınla, gelir elde ettikten sonra iOS’a geç.

EAS Build ile iOS Build Alma
Expo’nun EAS (Expo Application Services) servisi, Mac olmadan bile iOS build almanı sağlar.
Bulutta build alırsın, Xcode’a ihtiyacın yok.

# EAS CLI kur
npm install -g eas-cli

# Expo hesabına giriş yap
eas login

# Build konfigürasyonunu oluştur
eas build:configure

# iOS production build al
eas build --platform ios --profile production

509

Sifirdan AI App Gelistir & Sat — sakevoid & vibeeval

// eas.json — Build profilleri
{
"cli": {
"version": ">= 5.0.0"
},
"build": {
"development": {
"developmentClient": true,
"distribution": "internal",
"ios": {
"simulator": true
}
},
"preview": {
"distribution": "internal"
},
"production": {
"ios": {
"buildNumber": "1",
"resourceClass": "m-medium"
},
"android": {
"buildType": "app-bundle",
"versionCode": 1
}
}
},
"submit": {
"production": {
"ios": {
"appleId": "your@email.com",
"ascAppId": "1234567890",
"appleTeamId": "XXXXXXXXXX"
}
}
}
}

Build tamamlandığında EAS dashboard’da .ipa dosyasını indirirsin veya doğrudan App Store
Connect’e gönderirsin:

510

Sifirdan AI App Gelistir & Sat — sakevoid & vibeeval

# Build'i doğrudan App Store Connect'e gönder
eas submit --platform ios --profile production

App Store Connect’te Yapılacaklar
Build gönderildikten sonra appstoreconnect.apple.com adresine gir:
1. Yeni App Oluştur: “+” → “New App” → iOS seç, Bundle ID gir
2. Temel Bilgiler:
◦ App adı (30 karakter max)
◦ Subtitle (30 karakter max)
◦ Kategori (örn: Productivity, Photo & Video, Health & Fitness)
◦ İkincil kategori (opsiyonel ama önerilir)
3. Görseller (ZORUNLU):

Cihaz

Boyut (piksel)

Gerekli?

iPhone 6.7” (15 Pro Max)

1290 x 2796

✅ Zorunlu

iPhone 6.5” (14 Plus)

1284 x 2778

✅ Zorunlu

iPhone 5.5” (8 Plus)

1242 x 2208

Opsiyonel

iPad Pro 12.9”

2048 x 2732

iPad destekliyorsan zorunlu

Minimum 3, maksimum 10 screenshot yükleyebilirsin. İlk 3 screenshot kritik — arama
sonuçlarında bunlar görünür.

1. Açıklama ve Keywords:
◦ Description (4000 karakter max)
◦ Keywords (100 karakter max, virgülle ayrılmış)
◦ Promotional text (170 karakter, review’sız güncellenebilir)
◦ What’s New (güncelleme notları)
2. Privacy Policy: ZORUNLU. Bir URL olmalı (website’indeki /privacy sayfası yeterli)

511

Sifirdan AI App Gelistir & Sat — sakevoid & vibeeval

3. App Privacy: Hangi verileri topladığını beyan et. AI app için genellikle:
◦ Photos (analiz için)
◦ Usage Data (analytics)
◦ Identifiers (account)
◦ Diagnostics (crash reporting)

Review Süreci
Build ve bilgiler hazırsa “Submit for Review” butonuna bas.
Aşama


============================================================
## ASO - APP STORE OPTİMİZASYONU
============================================================


%4-6

Carousel

3-5 kart: feature by feature göster

%2-3

Testimonial

Gerçek kullanıcı yorumu + screenshot

%2-4

Bütçe stratejisi:

729

Sifirdan AI App Gelistir & Sat — sakevoid & vibeeval

Aşama

Günlük bütçe

Süre

Amaç

Test

$10-15

2 hafta

3-5 farklı creative test et

Optimize

$15-30

2 hafta

En iyi creative’e bütçe kaydır

Scale

$30-100

Devam

CPA hedefini koruyarak ölçekle

İPUCU: Meta Ads’te ilk 48 saat kritik. Kampanya yeni başladığında Facebook
öğrenme modunda. Bu sürede bütçeyi veya hedeflemeyi DEĞİŞTİRME. Algoritmayı
bozarsın. 48 saat bekle, sonra optimize et.

27.3.3 TikTok Ads
TikTok’ta reklam, normal içerik gibi görünen reklam yapmak demek. “Reklama benzemeyen
reklam” en iyi performansı verir.
Spark Ads — Organik görünen reklam:
Spark Ads, mevcut bir TikTok videosunu reklam olarak kullanmanı sağlar. Kendi videon olabilir
veya bir creator’ın videosu. Neden etkili?
• Kullanıcı reklamı “normal video” gibi görür
• Engagement oranı %2-3x daha yüksek (standart reklama göre)
• Like, yorum, paylaşım organik hesabına yansır
UGC style creative’ler:
TikTok’ta profesyonel, parlak reklamlar çalışmaz. Şu formüller çalışır:
1. “POV” formatı — “POV: AI ile cildimi analiz ettirdim” + tepki
2. “Bu app’i buldumda hayatım değişti” — Heyecanlı keşif anı
3. “3 AI app herkesin bilmesi gereken” — Senin app’in listenin 2.’si
4. Before/After — Kamerayı aç, selfie çek, sonucu göster
5. Green screen — App Store sayfanı arka plana koy, üstünden anlat
Budget: $20-50/gün başlangıç. TikTok Ads’in minimum optimizasyon süresi 7 gün.

730

Sifirdan AI App Gelistir & Sat — sakevoid & vibeeval

27.3.4 Google UAC (Universal App Campaigns)
Google UAC, Google’ın tam otomatik app install kampanyası. Sen sadece text, görsel ve video
ver — Google nerede göstereceğine kendisi karar verir.
Nerede görünür? - Google Search sonuçları - Google Play Store - YouTube - Google Display
Network (milyonlarca website) - Gmail - Google Discover
Asset’ler (kampanyanın yakıtı):
Asset Türü

Ne Gerekli?

Tavsiye

Text

5 farklı başlık (30 karakter), 5

Farklı

açıklama (90 karakter)

anlat

20 farklı boyutta banner

1200x628,

Görsel

açılardan

fayda

320x480,

300x250 minimum
Video

10-30 saniyelik demo

YouTube’a

yükle,

kampanyaya ekle
HTML5

Opsiyonel interaktif reklam

İleri seviye, gerekli değil

Bidding stratejisi:
• Target CPI (Cost Per Install): Hedef indirme maliyetini belirle ($1-3)
• Target CPA (Cost Per Action): In-app action hedefle (kayıt, ilk AI kullanım)
• Maximize conversions: Google’a “en çok indirmeyi getir” de, bütçeyi o optimize etsin
Yeni başlıyorsan Target CPI ile başla. Yeterli veri topladıktan sonra (50+ install) Target CPA’ya
geç.

27.3.5 Platform Karşılaştırması
Hangi platform senin app’ine en uygun? Bu tabloya bak:

731

Sifirdan AI App Gelistir & Sat — sakevoid & vibeeval

Ortalama

Hedefleme

CPI

Gücü

$1-3

Keyword

Platform

Apple
Search

Creative Format

En İyi Olduğu App Türü

App Store listing’in

Utility, productivity

Demografi + ilgi

Video,

Lifestyle, social, beauty

alanı + lookalike

image

bazlı

(yüksek intent)

Ads
Meta

$1.5-4

Ads
TikTok

$1-3

Ads
Google

$0.5-2

UAC

İlgi

alanı

+

carousel,

UGC video, Spark

Entertainment,

davranış

Ads

visual

Otomatik (Google

Text + image +

Geniş kitle, utility

seçer)

video

gen-z,

Bütçe önerisi — Yeni app, ilk 3 ay:
Kanal

Aylık bütçe

Beklenen indirme

Amaç

Apple Search Ads

$150-300

50-150

High intent kullanıcı

Meta Ads

$300-600

100-300

Ölçeklenebilir büyüme

TikTok Ads

$200-400

80-200

Viral potansiyel

Google UAC

$150-300

100-400

Geniş reach

TOPLAM

$800-1,600

330-1,050

Test + optimize

İlk 3 ayda amacın veri toplamak. Hangi platform, hangi creative, hangi keyword en ucuz
kullanıcıyı getiriyor? Veriyi topla, sonra bütçeyi kazanana kaydır.

PRO TIP: Hiçbir zaman tüm bütçeni tek platforma koyma. 70/20/10 kuralı uygula:
Bütçenin %70’i kanıtlanmış kanala, %20’si umut vaat edene, %10’u deneysel kanala. Bu
şekilde hem güvendesin hem yeni fırsatları kaçırmazsın.

732

Sifirdan AI App Gelistir & Sat — sakevoid & vibeeval

27.4 İçerik Takvimi — Tüm Kanalları Yönet
Tüm bu kanalları yönetmek bunaltıcı gelebilir. Ama bir sistematik ile tek kişi bunu rahatlıkla
yönetebilir.
Haftalık içerik takvimi (solo developer için):
Gün

Platform

İçerik

Süre


============================================================
## ONBOARDING
============================================================


-- supabase/migrations/20240115120000_add_skin_type_to_profiles.sql

-- UP (değişikliği uygula)
ALTER TABLE public.profiles
ADD COLUMN skin_type TEXT CHECK (skin_type IN ('oily', 'dry', 'combination',
'normal', 'sensitive'));

ALTER TABLE public.profiles
ADD COLUMN onboarding_completed BOOLEAN DEFAULT false;

CREATE INDEX idx_profiles_skin_type ON public.profiles(skin_type);

# Migration'ı uygula (lokal)
supabase db push

# Migration'ı production'a uygula
supabase db push --linked

# Migration durumunu kontrol et
supabase migration list

Up/Down Migration
Up migration: Değişikliği uygular (sütun ekle, tablo oluştur). Down migration: Değişikliği geri
alır (sütun sil, tablo kaldır).

393

Sifirdan AI App Gelistir & Sat — sakevoid & vibeeval

-- UP: Yeni tablo ekle
CREATE TABLE public.notifications (
id UUID DEFAULT gen_random_uuid() PRIMARY KEY,
user_id UUID REFERENCES public.profiles(id) ON DELETE CASCADE,
title TEXT NOT NULL,
body TEXT,
is_read BOOLEAN DEFAULT false,
created_at TIMESTAMPTZ DEFAULT NOW()
);

-- DOWN: Tabloyu kaldır (geri alma)
-- DROP TABLE IF EXISTS public.notifications;

DİKKAT: Production’da Dikkatli Ol
Production veritabanında DROP TABLE veya DROP COLUMN çalıştırmak veri kaybına
neden olur. Production’da migration yapmadan önce: 1) Yedek al, 2) Önce staging’de
test et, 3) Geri dönüş planın olsun. Sütun silmek yerine deprecated olarak işaretle ve
sonraki sürümde sil.

CI/CD’de Migration
GitHub Actions ile her deploy’da migration otomatik çalıştırılabilir:

394

Sifirdan AI App Gelistir & Sat — sakevoid & vibeeval

# .github/workflows/deploy.yml
name: Deploy
on:
push:
branches: [main]

jobs:
deploy:
runs-on: ubuntu-latest
steps:
- uses: actions/checkout@v4

- uses: supabase/setup-cli@v1
with:
version: latest

- name: Link Supabase project
run: supabase link --project-ref ${{ secrets.SUPABASE_PROJECT_REF }}
env:
SUPABASE_ACCESS_TOKEN: ${{ secrets.SUPABASE_ACCESS_TOKEN }}

- name: Run migrations
run: supabase db push
env:
SUPABASE_ACCESS_TOKEN: ${{ secrets.SUPABASE_ACCESS_TOKEN }}

- name: Deploy Edge Functions
run: supabase functions deploy
env:
SUPABASE_ACCESS_TOKEN: ${{ secrets.SUPABASE_ACCESS_TOKEN }}

Bu şekilde main branch’e push yaptığında migration otomatik çalışır ve edge function’lar
deploy olur.

395

Sifirdan AI App Gelistir & Sat — sakevoid & vibeeval

13.4 Seed Data
Test Verisi Oluşturma
Development ortamında gerçekçi test verisi olmadan çalışmak çok zor. Boş tablolarla UI
geliştirmek, edge case’leri yakalamak, sayfalama testleri yapmak imkansız.

396

Sifirdan AI App Gelistir & Sat — sakevoid & vibeeval

Seed Script — Tam Örnek

397

Sifirdan AI App Gelistir & Sat — sakevoid & vibeeval

-- supabase/seed.sql


============================================================
## RATE LIMITING
============================================================


Backend

Auth kontrolü: kullanıcı giriş yapmış mı?

4

Veritabanı

Kullanıcının kalan hakkını kontrol et (3/5
kalmış)

5

Backend

Rate limit kontrolü: son 1 dakikada kaç
istek attı?

6

Depolama

Orijinal fotoğrafı depola (backup)

7

Backend

Fotoğrafı AI API’ye gönderilecek formata
çevir

8

AI Motoru

Stable Diffusion API’ye gönder, anime stile
çevrilmiş görsel üret

9

Depolama

Üretilen görseli depola

10

Veritabanı

Kalan hakkı güncelle (3→2), kullanım logla

11

Backend

Sonucu frontend’e gönder

12

Frontend

Sonucu

kullanıcıya

göster

(güzel

animasyonla)

Kullanıcı sadece 1 ve 12’yi görür. Ama arka planda 12 adım çalışır. Ve tüm bunlar 2-10 saniye
içinde olur.

60

Sifirdan AI App Gelistir & Sat — sakevoid & vibeeval

2.2 REST API Açıklaması
“API” kelimesini çok duyacaksın bu kitapta. Eğer tam olarak ne olduğunu anlamadıysan, şimdi
bir daha asla unutmayacağın bir açıklama geliyor.

Garson Metaforu
Bir restoranda oturduğunu düşün:
Restoran

Yazılım Dünyası

Sen (müşteri)

Frontend (kullanıcı arayüzü)

Garson

API

Menü

API Dokümantasyonu

Sipariş notu

============================================================
## KVKK & GİZLİLİK
============================================================

Realtime

WebSocket ile anlık güncellemeler

Messaging

Push notification, SMS, e-posta (yerleşik!)

Ne Zaman Appwrite Tercih Edilir?
1. Self-hosting istiyorsan: Verinin tamamen senin sunucunda kalmasını istiyorsan (KVKK/
GDPR hassasiyeti), Appwrite tek komutla Docker ile kurulur.

docker run -it --rm \
--volume /var/run/docker.sock:/var/run/docker.sock \
--volume "$(pwd)"/appwrite:/usr/src/code/appwrite:rw \
--entrypoint="install" \
appwrite/appwrite:1.5.7

2. Çoklu dil desteği: Serverless fonksiyonlarını Node.js, Python, PHP, Dart ve Ruby ile
yazabilirsin. Supabase sadece Deno destekler.
3. Dahili push notification: Supabase’de üçüncü parti gereken push notification, Appwrite’ta
built-in. Firebase’e bağımlılık olmadan notification gönderebilirsin.
4. Görsel işleme: Storage’da yüklenen görselleri otomatik resize, crop, format dönüşümü
yapabilir. AI app’lerde fotoğraf yükleme/işleme çok yaygın — bu özellik işe yarar.

362

Sifirdan AI App Gelistir & Sat — sakevoid & vibeeval

Appwrite vs Supabase
Özellik

Appwrite

Supabase

Veritabanı

MariaDB (Document-like)

PostgreSQL (SQL)

SQL Sorguları

❌ Kendi API’si

✅ Tam SQL

Self-hosting

✅ Çok kolay (Docker)

✅ Var ama karmaşık

Push Notification

✅ Yerleşik

❌ Yok

Görsel İşleme

✅ Yerleşik

❌ Yok

Serverless Diller

Node, Python, PHP, Dart

Deno

Vector/AI

❌ Yok

✅ pgvector

Ücretsiz Tier

75K istek/ay (Cloud)

500K Edge Function/ay

Öğrenme Eğrisi

Düşük

Orta

363

Sifirdan AI App Gelistir & Sat — sakevoid & vibeeval

Kod Örneği
import { Client, Account, Databases } from 'appwrite';

const client = new Client()
.setEndpoint('https://cloud.appwrite.io/v1')
.setProject('PROJE_ID');

const account = new Account(client);
const databases = new Databases(client);

// Giriş yap
await account.createEmailPasswordSession('user@email.com', 'password123');

// Veri ekle
await databases.createDocument(
'DATABASE_ID',
'COLLECTION_ID',
'unique()',
{
user_id: 'user123',
analysis_result: { skin_type: 'oily', score: 75 },
created_at: new Date().toISOString(),
}
);

// Veri sorgula
const results = await databases.listDocuments(
'DATABASE_ID',
'COLLECTION_ID',
[
Query.equal('user_id', 'user123'),
Query.orderDesc('created_at'),
Query.limit(10),
]
);

364

============================================================
## ERROR HANDLING
============================================================

Güvenlik

Hata olup olmadığını kontrol et

Hata handle etme

status === 429

Rate limit kontrolü

Kullanıcıyı bilgilendir

catch (error)

Beklenmeyen hataları yakala

App crash etmesin

finally

Her durumda loading’i kapat

UX: sonsuz spinner olmasın

Bearer
response.ok

kontrol

PRO TIP: finally bloğu altın değerinde. Hata olsa da olmasa da loading state’i kapatır.
Bunu unutursan kullanıcı sonsuza kadar dönen bir spinner görür ve app’i siler.

Loading State’leri
AI işlemleri genellikle 2-30 saniye sürer. Bu sürede kullanıcıyı bilgilendirmek kritik:

70

Sifirdan AI App Gelistir & Sat — sakevoid & vibeeval

Süre

Ne Göster?

Örnek

0-2 saniye

Basit spinner

Yükleniyor…

2-5 saniye

Progress mesajı

“Görseliniz
oluşturuluyor…”

5-15 saniye

Adım adım progress

“Stili

analiz

ediliyor…

kartları,

ipuçları

============================================================
## 7 GÜNLÜK MVP PLANI
============================================================


git → AI çalışsın → sonuç
görünsün
Error handling

API hata verirse ne olacak?

30 dk

Loading state, hata mesajı

Gün 4 çıktısı: Core AI feature çalışıyor! Butona tıkla, AI çalışsın, sonuç ekranda görünsün. Bu
en kritik gün.
DİKKAT: Gün 4 sonunda core feature çalışmıyorsa, Gün 5-6-7’yi erteleme. Core feature
olmadan auth veya ödeme eklemenin bir anlamı yok. Önce çekirdek, sonra kabuk.

99

Sifirdan AI App Gelistir & Sat — sakevoid & vibeeval

📅 Gün 5: Auth + Kullanıcı Yönetimi
Görev

Detay

Süre

Supabase Auth

Email/password + Google login

1 saat

kurulumu
Login/Register ekranı

UI tasarımı + form validasyonu

1 saat

Protected routes

Giriş yapmamış kullanıcıyı login’e

30 dk

yönlendir
Profil ekranı

Kullanıcı

bilgileri

+

kullanım

1 saat

istatistiği
Kalan hak gösterimi

“3/5 üretim hakkın kaldı” UI’ı

30 dk

Onboarding

İlk açılış: 3 slide’lık tanıtım

30 dk

Gün 5 çıktısı: Kullanıcı giriş yapabiliyor, profil görüyor, kullanım limiti çalışıyor.

📅 Gün 6: Ödeme + Monetizasyon
Görev

Detay

Fiyat belirleme

Ücretsiz

Süre
(5/gün)

+

Premium

30 dk

(sınırsız, $X/ay veya hafta)
Paywall ekranı

Limit dolunca “Premium’a geç”

1 saat

ekranı
Ödeme entegrasyonu

RevenueCat (mobil) veya Stripe

2 saat

(web) kurulumu
Premium kontrol

Backend’de: kullanıcı premium

30 dk

mı? Limiti kaldır
Restore purchase

Kullanıcı app’i silip geri yüklerse

30 dk

premium devam etsin
Test

Sandbox/test
akışını test et

100

modda

ödeme

30 dk

Sifirdan AI App Gelistir & Sat — sakevoid & vibeeval

Gün 6 çıktısı: Ücretsiz kullanıcı limit görüyor, premium’a geçiş çalışıyor, ödeme akışı test
edilmiş.
PRO TIP: İlk MVP’de ödeme “mükemmel” olmak zorunda değil. Basit bir paywall +
Stripe Checkout linki bile yeterli. Kullanıcı app’i beğeniyorsa, ödeme yapmak için biraz
zahmet çekmeye razı. Ödeme mükemmelliği değil, core feature mükemmelliği önce
gelir.

📅 Gün 7: Test + Bug Fix + Deploy
Görev

Detay

Süre

Tam akış testi

Kayıt → Login → Core feature →

1 saat

Sonuç → Paylaş → Ödeme →
Premium
5 kişiye test ettir

Arkadaş/aile’ye “bunu dene” de,

1 saat

ekranı kaydetsinler
Bug fix

Test’te çıkan hataları düzelt (en

2 saat

kritik 5’i)
Deploy

Web: Vercel’e deploy / Mobil:

1 saat

EAS Build ile test APK/IPA
README + screenshots

Landing page veya App Store

30 dk

listesi için görseller
Kutla 🎉

Elinde çalışan bir AI app var!

Paha biçilemez

Gün 7 çıktısı: Çalışan, deploy edilmiş, 5 kişi tarafından test edilmiş bir MVP.

101

Sifirdan AI App Gelistir & Sat — sakevoid & vibeeval

7 Günlük Plan Özet Tablosu
Gün

Odak

Ana Araç

Çıktı

1

Fikir + Setup

GitHub, hesaplar

Repo + plan hazır

2

UI/UX

Vibe coding aracı

Ekranlar + navigasyon

3

Backend + DB

Supabase

API

endpoint’ler

+

tablolar
4

AI Entegrasyon

OpenAI/Replicate

Core feature çalışıyor
⭐

5

Auth

Supabase Auth

Login + profil + limit

6

Ödeme

RevenueCat/Stripe

Paywall + premium

7

Test + Deploy

Vercel/EAS

Canlı MVP 🚀

3.5 MVP Mindset
7 günlük planı uygulamadan önce zihin yapını doğru kurman lazım. Çoğu kişi MVP’yi batıran
aynı tuzağa düşüyor: mükemmeliyetçilik.

“Perfect is the Enemy of Shipped”
❌ Mükemmeliyetçi

✅ MVP Builder

“Önce 20 özellik ekleyeyim”

“3 özellik yeter, çıkayım”

“UI piksel piksel mükemmel olsun”

“Kullanılabilir olsun, güzel sonra olur”

“Her edge case handle edilsin”

“Ana akış çalışsın, edge case sonra”

“Ödeme sistemi 5 farklı yöntem desteklesin”

“Stripe Checkout linki yeter”

“10 dil desteklesin”

“Tek dil (İngilizce veya hedef pazar dili)”

“Logo, marka, renk paleti mükemmel olsun”

“Emoji logo bile yeter”

3 ay sonra hâlâ “yapıyorum” diyor

7 günde canlı, kullanıcı alıyor

102

Sifirdan AI App Gelistir & Sat — sakevoid & vibeeval

Feature Creep Tuzağı
Feature creep: “Bi de şunu eklesem… bi de şunu yapsa…” döngüsü. Her yeni özellik seni
lansmandan uzaklaştırır.
Korunma yöntemi: MVP Feature Checklist
Core feature’ı belirledikten sonra her yeni fikir için bu soruyu sor:
“Bu özellik olmadan app’in core değerini sunabilir miyim?”

Cevap “evet” ise → V2’ye bırak. Cevap “hayır” ise → MVP’ye ekle.

MVP’de Olması Gerekenler (Minimum)
#

Özellik

Neden Lazım?

1

Auth (giriş/kayıt)

Kullanıcıyı tanımak için

2

Core AI feature

App’in varlık sebebi

3

Sonuç gösterimi

Kullanıcı çıktıyı görmeli

4

Paywall

Para kazanma yolu

5

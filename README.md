import { createFileRoute } from "@tanstack/react-router";
import { useState } from "react";

export const Route = createFileRoute("/")({
  head: () => ({
    meta: [
      { title: "Maison Moka — Pâtisserie & Coffee Shop à Marrakech" },
      {
        name: "description",
        content:
          "Maison Moka, adresse premium à Marrakech : tiramisus artisanaux, boissons signatures matcha, ube et frappuccinos dans un décor calme et élégant.",
      },
      { property: "og:title", content: "Maison Moka — Marrakech" },
      {
        property: "og:description",
        content:
          "Tiramisu artisanal, boissons signatures, ambiance raffinée à Marrakech.",
      },
      { property: "og:type", content: "website" },
      { property: "og:url", content: "/" },
    ],
    links: [{ rel: "canonical", href: "/" }],
  }),
  component: Index,
});

type Lang = "fr" | "en";

const t = {
  fr: {
    tagline: "Douceur & raffinement",
    navMenu: "Menu",
    navHouse: "Maison",
    navReviews: "Avis",
    navContact: "Contact",
    call: "Appeler",
    eyebrowHero: "Pâtisserie · Coffee shop · Marrakech",
    heroTitle: "Tiramisu artisanal, boissons signatures, ambiance raffinée.",
    heroLead:
      "Maison Moka est une adresse premium à Marrakech pensée pour les amateurs de tiramisu, matcha, ube et pauses gourmandes dans un décor calme et élégant.",
    viewMenu: "Voir le menu",
    instagram: "Instagram",
    signature: "Signature",
    signatureName: "Crème de Pistache",
    googleRating: "Google rating",
    reviewsLabel: "reviews",
    artisanTiramisu: "Tiramisus artisanaux",
    matchaUbe: "Matcha & Ube signatures",
    openDaily: "OUVERT TOUS LES JOURS",
    hours: "11h – 23h",
    eyebrowMenu: "Menu",
    menuTitle: "Les signatures",
    menuIntro:
      "Une carte courte, lisible et premium : tiramisus artisanaux, boissons froides, cafés chauds et frappuccinos.",
    tiramisusHeading: "Tiramisus — 75 DH",
    drinksHeading: "Boissons",
    drinksExtras:
      "Extras : sirops vanille, coco, chocolat, mango. Laits végétaux +10 DH. Format canette +10 DH.",
    eyebrowHouse: "La maison",
    houseTitle: "Une pause douce, calme et élégante.",
    houseBody:
      "Les avis parlent d'un lieu beau, cosy et accueillant, parfait pour se poser, lire, travailler ou partager un dessert. Le site garde cette sensation : propre, premium, pas trop chargé.",
    eyebrowReviews: "Avis clients",
    reviewsTitle: "Ce que les clients retiennent",
    eyebrowContact: "Contact",
    contactTitle: "Passez à la maison.",
    address: "📍 Résidence Majorelle, 12 Rue Mekka, Marrakech 40000",
    schedule: "🕒 Tous les jours · 11h – 23h",
    phone: "📞 +212 600 912 813",
    insta: "📸 @maisonmoka___",
    footer: "Maison Moka © 2026 · Concept website preview",
  },
  en: {
    tagline: "Sweetness & refinement",
    navMenu: "Menu",
    navHouse: "House",
    navReviews: "Reviews",
    navContact: "Contact",
    call: "Call",
    eyebrowHero: "Pastry · Coffee shop · Marrakech",
    heroTitle: "Artisan tiramisu, signature drinks, refined atmosphere.",
    heroLead:
      "Maison Moka is a premium address in Marrakech designed for lovers of tiramisu, matcha, ube and gourmet breaks in a calm, elegant setting.",
    viewMenu: "View menu",
    instagram: "Instagram",
    signature: "Signature",
    signatureName: "Pistachio Cream",
    googleRating: "Google rating",
    reviewsLabel: "reviews",
    artisanTiramisu: "Artisan tiramisus",
    matchaUbe: "Matcha & Ube signatures",
    openDaily: "OPEN DAILY",
    hours: "11am – 11pm",
    eyebrowMenu: "Menu",
    menuTitle: "The signatures",
    menuIntro:
      "A short, clear and premium menu: artisan tiramisus, cold drinks, hot coffees and frappuccinos.",
    tiramisusHeading: "Tiramisus — 75 DH",
    drinksHeading: "Drinks",
    drinksExtras:
      "Extras: vanilla, coconut, chocolate, mango syrups. Plant-based milks +10 DH. Canned format +10 DH.",
    eyebrowHouse: "The house",
    houseTitle: "A soft, calm and elegant break.",
    houseBody:
      "Reviews describe a beautiful, cozy and welcoming place — perfect to sit down, read, work or share a dessert. The site keeps that feeling: clean, premium, never cluttered.",
    eyebrowReviews: "Customer reviews",
    reviewsTitle: "What customers remember",
    eyebrowContact: "Contact",
    contactTitle: "Come visit the house.",
    address: "📍 Résidence Majorelle, 12 Rue Mekka, Marrakech 40000",
    schedule: "🕒 Every day · 11am – 11pm",
    phone: "📞 +212 600 912 813",
    insta: "📸 @maisonmoka___",
    footer: "Maison Moka © 2026 · Concept website preview",
  },
} as const;

const tiramisus = {
  fr: [
    { name: "Poire Vanille de Madagascar", desc: "Poire pochée au sirop léger, vanille de Madagascar, crème mascarpone et biscuit maison." },
    { name: "Crème de Pistache", desc: "Crème de pistache onctueuse, mascarpone légère et biscuit cuillère moelleux." },
    { name: "Mangue Coco Exotique", desc: "Mangue fraîche, coco râpée, crème mascarpone et biscuit cuillère maison." },
    { name: "Chocolat Éclat de Noisette", desc: "Ganache chocolat au lait, éclats de noisettes torréfiées et mousse mascarpone." },
    { name: "Éclat de Country Nutella", desc: "Nutella généreux, éclats croustillants de Country, mascarpone et biscuit imbibé." },
    { name: "Délice Café", desc: "Crème mascarpone aérienne et biscuit maison infusé au café Arabica." },
    { name: "Caramel Beurre Salé Noix de Pécan", desc: "Caramel beurre salé maison, noix de pécan grillées et mascarpone montée." },
    { name: "Framboise Pistache Kunafa", desc: "Pistache onctueuse, mascarpone, kunafa, framboises fraîches et crème pistache gourmande." },
  ],
  en: [
    { name: "Madagascar Vanilla Pear", desc: "Pear poached in light syrup, Madagascar vanilla, mascarpone cream and house biscuit." },
    { name: "Pistachio Cream", desc: "Smooth pistachio cream, light mascarpone and soft ladyfinger biscuit." },
    { name: "Exotic Mango Coconut", desc: "Fresh mango, shredded coconut, mascarpone cream and house ladyfinger biscuit." },
    { name: "Chocolate Hazelnut Crunch", desc: "Milk chocolate ganache, roasted hazelnut shards and mascarpone mousse." },
    { name: "Country Nutella Crunch", desc: "Generous Nutella, crunchy Country shards, mascarpone and soaked biscuit." },
    { name: "Coffee Delight", desc: "Airy mascarpone cream and house biscuit infused with Arabica coffee." },
    { name: "Salted Caramel Pecan", desc: "House salted-butter caramel, roasted pecans and whipped mascarpone." },
    { name: "Raspberry Pistachio Kunafa", desc: "Smooth pistachio, mascarpone, kunafa, fresh raspberries and gourmet pistachio cream." },
  ],
} as const;

const drinks: [string, string][] = [
  ["Matcha", "45 / 55 DH"],
  ["Matcha Mangue", "45 / 55 DH"],
  ["Matcha Fraise", "45 / 55 DH"],
  ["Ube Coco", "40 / 55 DH"],
  ["Thé Glacé", "45 / 55 DH"],
  ["Cocktail du Jour", "40 / 55 DH"],
  ["Expresso", "25 DH"],
  ["Chocolat Chaud", "35 DH"],
  ["Café Latte", "35 DH"],
  ["Cappuccino", "35 DH"],
  ["Macchiato", "30 DH"],
  ["Mochaccino", "38 DH"],
  ["Iced Latte", "45 / 55 DH"],
  ["Iced Macchiato", "45 / 55 DH"],
  ["Iced Mochaccino", "45 / 55 DH"],
  ["Frappuccino Chocolat", "45 / 55 DH"],
  ["Frappuccino Caramel", "45 / 55 DH"],
  ["Frappuccino Vanille", "40 / 55 DH"],
];

const reviewsData = {
  fr: [
    { title: "Tiramisus à tomber", body: "Les clients parlent surtout de desserts très gourmands et d'une vraie qualité artisanale." },
    { title: "Boissons très esthétiques", body: "Matcha, ube, frappuccino et boissons signatures sont souvent cités dans les avis." },
    { title: "Lieu apaisant", body: "Un endroit calme, propre et accueillant pour se poser, lire ou travailler." },
  ],
  en: [
    { title: "Stunning tiramisus", body: "Customers rave about the indulgent desserts and genuine artisan quality." },
    { title: "Beautiful drinks", body: "Matcha, ube, frappuccino and signature drinks come up often in reviews." },
    { title: "Soothing space", body: "A calm, clean and welcoming spot to sit down, read or work." },
  ],
} as const;

function Btn({
  href,
  dark,
  children,
  light,
}: {
  href: string;
  dark?: boolean;
  light?: boolean;
  children: React.ReactNode;
}) {
  const base =
    "inline-block px-6 py-3.5 rounded-full uppercase tracking-[0.16em] text-xs transition-all duration-200 hover:-translate-y-0.5 hover:shadow-[0_14px_30px_rgba(38,23,16,0.14)]";
  const variant = dark
    ? "bg-brown text-white border border-brown"
    : light
      ? "bg-white text-brown border border-white"
      : "border border-[rgba(38,23,16,0.18)]";
  return (
    <a href={href} className={`${base} ${variant}`}>
      {children}
    </a>
  );
}

function LangToggle({ lang, setLang }: { lang: Lang; setLang: (l: Lang) => void }) {
  const baseSeg = "px-3 py-1.5 text-[11px] uppercase tracking-[0.18em] rounded-full transition-colors";
  return (
    <div className="inline-flex items-center bg-white/60 border border-[rgba(38,23,16,0.18)] rounded-full p-1">
      <button
        type="button"
        onClick={() => setLang("fr")}
        className={`${baseSeg} ${lang === "fr" ? "bg-brown text-white" : "text-muted"}`}
        aria-pressed={lang === "fr"}
      >
        FR
      </button>
      <button
        type="button"
        onClick={() => setLang("en")}
        className={`${baseSeg} ${lang === "en" ? "bg-brown text-white" : "text-muted"}`}
        aria-pressed={lang === "en"}
      >
        EN
      </button>
    </div>
  );
}

function Index() {
  const [lang, setLang] = useState<Lang>("fr");
  const c = t[lang];

  return (
    <div className="min-h-screen">
      {/* NAV */}
      <header className="sticky top-0 z-10 bg-[rgba(246,239,230,0.9)] backdrop-blur-xl border-b border-[rgba(38,23,16,0.12)]">
        <div className="max-w-[1200px] mx-auto px-6 py-5 flex items-center justify-between gap-5">
          <div>
            <div className="font-serif tracking-[0.35em] text-[20px] max-[900px]:text-base max-[900px]:tracking-[0.25em]">
              MAISON MOKA
            </div>
            <div className="text-[10px] uppercase tracking-[0.28em] text-muted mt-1">
              {c.tagline}
            </div>
          </div>
          <nav className="hidden md:flex gap-7 text-xs uppercase tracking-[0.18em] text-muted">
            <a href="#menu">{c.navMenu}</a>
            <a href="#maison">{c.navHouse}</a>
            <a href="#avis">{c.navReviews}</a>
            <a href="#contact">{c.navContact}</a>
          </nav>
          <div className="flex items-center gap-3">
            <LangToggle lang={lang} setLang={setLang} />
            <Btn href="tel:+212600912813" dark>{c.call}</Btn>
          </div>
        </div>
      </header>

      {/* HERO */}
      <section className="max-w-[1200px] mx-auto px-6 pt-[70px] pb-[100px] grid grid-cols-1 lg:grid-cols-[1.05fr_0.95fr] gap-14 items-center">
        <div>
          <div className="uppercase tracking-[0.28em] text-gold text-xs mb-5">
            {c.eyebrowHero}
          </div>
          <h1 className="font-serif font-normal text-[clamp(54px,8vw,104px)] leading-[0.92] tracking-[-0.06em] m-0">
            {c.heroTitle}
          </h1>
          <p className="text-[19px] leading-[1.75] text-muted max-w-[620px] mt-7">
            {c.heroLead}
          </p>
          <div className="flex gap-3.5 flex-wrap mt-9">
            <Btn href="#menu" dark>{c.viewMenu}</Btn>
            <Btn href="https://instagram.com/maisonmoka___">{c.instagram}</Btn>
          </div>
        </div>

        <div
          className="relative min-h-[610px] rounded-[52px] p-[18px] overflow-hidden shadow-[0_35px_90px_rgba(38,23,16,0.18)]"
          style={{
            background:
              "linear-gradient(135deg,#fffaf3 0%,#d7b99a 47%,#4b3024 100%)",
          }}
        >
          <div
            className="absolute pointer-events-none"
            style={{
              inset: "-80px",
              background:
                "radial-gradient(circle at 30% 20%,rgba(255,255,255,.9),transparent 30%),radial-gradient(circle at 75% 80%,rgba(255,255,255,.26),transparent 35%)",
            }}
          />
          <div className="relative h-full rounded-[38px] p-[34px] bg-white/30 border border-white/60 backdrop-blur-md flex flex-col justify-between">
            <div>
              <div className="uppercase tracking-[0.28em] text-[11px] text-[#5b473d]">
                {c.signature}
              </div>
              <div className="font-serif text-[52px] leading-[0.98] tracking-[-0.04em] mt-3">
                {c.signatureName}
              </div>
              <div
                className="w-[245px] h-[245px] mx-auto mt-12 mb-5 relative"
                style={{
                  borderRadius: "42% 42% 35% 35%",
                  background:
                    "linear-gradient(#f7f1df 0 28%,#a7c979 28% 34%,#fff6e7 34% 58%,#d5a05d 58% 64%,#fff6e7 64%)",
                  boxShadow:
                    "inset 0 0 0 10px rgba(255,255,255,.4),0 25px 55px rgba(38,23,16,.22)",
                }}
              >
                <div
                  className="absolute left-9 right-9 flex items-center justify-center text-[10px] tracking-[0.16em] text-white"
                  style={{
                    top: "-28px",
                    height: "52px",
                    borderRadius: "50%",
                    background:
                      "linear-gradient(135deg,#e5d6ba,#b88f58)",
                  }}
                >
                  MAISON MOKA
                </div>
              </div>
            </div>
            <div className="grid grid-cols-2 gap-3.5">
              <div className="bg-white/60 rounded-[24px] p-[17px] text-[#5b473d] text-sm">
                <strong>4.9★</strong> {c.googleRating}
              </div>
              <div className="bg-white/60 rounded-[24px] p-[17px] text-[#5b473d] text-sm">
                <strong>238</strong> {c.reviewsLabel}
              </div>
              <div className="bg-white/60 rounded-[24px] p-[17px] text-[#5b473d] text-sm">
                {c.artisanTiramisu}
              </div>
              <div className="bg-white/60 rounded-[24px] p-[17px] text-[#5b473d] text-sm">
                {c.matchaUbe}
              </div>
            </div>
          </div>
          <div className="absolute -left-3.5 bottom-8 bg-brown text-white rounded-[28px] px-7 py-6 shadow-[0_20px_45px_rgba(0,0,0,0.18)] max-[900px]:static max-[900px]:inline-block max-[900px]:mt-4">
            <div className="text-[10px] uppercase tracking-[0.28em] opacity-70">{c.openDaily}</div>
            <div className="font-serif text-[22px] mt-1">{c.hours}</div>
          </div>
        </div>
      </section>

      {/* MENU */}
      <section id="menu" className="px-6 py-[95px]">
        <div className="max-w-[1200px] mx-auto">
          <div className="flex flex-col md:flex-row md:items-end md:justify-between gap-9 mb-11">
            <div>
              <div className="uppercase tracking-[0.28em] text-gold text-xs mb-4">{c.eyebrowMenu}</div>
              <h2 className="font-serif font-normal text-[clamp(44px,6vw,82px)] leading-[0.96] tracking-[-0.05em] m-0">
                {c.menuTitle}
              </h2>
            </div>
            <p className="text-muted text-[17px] leading-[1.7] max-w-[470px]">
              {c.menuIntro}
            </p>
          </div>

          <div className="rounded-[44px] bg-white/60 p-8 shadow-[0_28px_70px_rgba(38,23,16,0.08)] border border-white/60">
            <h3 className="font-serif text-[34px] font-normal m-0 mb-6">
              {c.tiramisusHeading}
            </h3>
            <div className="grid grid-cols-1 md:grid-cols-2 gap-4">
              {tiramisus[lang].map((item) => (
                <div key={item.name} className="bg-cream border border-[rgba(38,23,16,0.1)] rounded-[28px] p-6">
                  <div className="flex justify-between gap-4">
                    <h4 className="m-0 text-[21px] font-semibold">{item.name}</h4>
                    <div className="whitespace-nowrap text-gold text-sm mt-1">75 DH</div>
                  </div>
                  <p className="text-muted text-sm leading-[1.65] mt-3 mb-0">{item.desc}</p>
                </div>
              ))}
            </div>
          </div>

          <div className="mt-6 bg-brown text-white rounded-[44px] p-8 shadow-[0_28px_70px_rgba(38,23,16,0.14)]">
            <h3 className="font-serif text-[34px] font-normal m-0">{c.drinksHeading}</h3>
            <div className="grid grid-cols-1 md:grid-cols-3 gap-3 mt-5">
              {drinks.map(([name, price]) => (
                <div key={name} className="flex justify-between gap-3 bg-white/10 rounded-[18px] px-[18px] py-4">
                  <span>{name}</span>
                  <span className="text-white/65 text-sm whitespace-nowrap">{price}</span>
                </div>
              ))}
            </div>
            <p className="text-white/65 text-sm mt-6 mb-0">
              {c.drinksExtras}
            </p>
          </div>
        </div>
      </section>

      {/* STORY */}
      <section id="maison" className="px-6 py-[95px]" style={{ background: "#efe2d4" }}>
        <div className="max-w-[1200px] mx-auto grid grid-cols-1 lg:grid-cols-[0.9fr_1.1fr] gap-14 items-center">
          <div
            className="min-h-[500px] rounded-[48px] p-[30px] shadow-[inset_0_0_0_1px_rgba(255,255,255,0.6)]"
            style={{ background: "linear-gradient(180deg,#f7efe4,#d4b79c)" }}
          >
            <div
              className="h-full rounded-[34px] relative overflow-hidden"
              style={{
                background:
                  "linear-gradient(180deg,#fbf5ec 0 40%,#ffffff 40% 52%,#8b5a42 52%)",
                minHeight: "440px",
              }}
            >
              <div
                className="absolute"
                style={{
                  left: "10%",
                  right: "10%",
                  top: "22%",
                  height: "22%",
                  borderRadius: "16px",
                  background:
                    "repeating-linear-gradient(90deg,#efe7d9 0 44px,#c8d9b0 44px 76px,#dbc0a6 76px 104px)",
                  boxShadow: "0 18px 45px rgba(0,0,0,.12)",
                }}
              />
              <div
                className="absolute font-serif"
                style={{ right: "8%", top: "8%", fontSize: "26px", color: "#b88745" }}
              >
                Pour mille Moka
              </div>
            </div>
          </div>
          <div>
            <div className="uppercase tracking-[0.28em] text-gold text-xs mb-4">{c.eyebrowHouse}</div>
            <h2 className="font-serif font-normal text-[clamp(44px,6vw,82px)] leading-[0.96] tracking-[-0.05em] m-0">
              {c.houseTitle}
            </h2>
            <p className="text-muted text-[17px] leading-[1.7] mt-6 max-w-[520px]">
              {c.houseBody}
            </p>
          </div>
        </div>
      </section>

      {/* REVIEWS */}
      <section id="avis" className="px-6 py-[95px]">
        <div className="max-w-[1200px] mx-auto">
          <div className="uppercase tracking-[0.28em] text-gold text-xs mb-4">{c.eyebrowReviews}</div>
          <h2 className="font-serif font-normal text-[clamp(44px,6vw,82px)] leading-[0.96] tracking-[-0.05em] m-0">
            {c.reviewsTitle}
          </h2>
          <div className="grid grid-cols-1 md:grid-cols-3 gap-[18px] mt-11">
            {reviewsData[lang].map((r) => (
              <div key={r.title} className="bg-white/65 rounded-[32px] p-[30px] shadow-[0_20px_55px_rgba(38,23,16,0.06)]">
                <div className="text-[#b88745] text-2xl mb-4">★★★★★</div>
                <h3 className="text-[23px] m-0 mb-2.5 font-serif font-normal">{r.title}</h3>
                <p className="text-muted leading-[1.65] m-0">{r.body}</p>
              </div>
            ))}
          </div>
        </div>
      </section>

      {/* CONTACT */}
      <section id="contact" className="px-6 py-[95px]">
        <div className="max-w-[1200px] mx-auto">
          <div className="bg-brown text-white rounded-[50px] p-12 grid grid-cols-1 lg:grid-cols-2 gap-11 items-end shadow-[0_32px_80px_rgba(38,23,16,0.18)]">
            <div>
              <div className="uppercase tracking-[0.28em] text-gold text-xs mb-4">{c.eyebrowContact}</div>
              <h2 className="font-serif font-normal text-[clamp(40px,5vw,68px)] leading-[0.96] tracking-[-0.04em] m-0">
                {c.contactTitle}
              </h2>
            </div>
            <div className="space-y-4">
              <p className="text-white/80 text-lg leading-[1.7] m-0">{c.address}</p>
              <p className="text-white/80 text-lg leading-[1.7] m-0">{c.schedule}</p>
              <p className="text-white/80 text-lg leading-[1.7] m-0">{c.phone}</p>
              <p className="text-white/80 text-lg leading-[1.7] m-0">{c.insta}</p>
              <div className="flex gap-3.5 flex-wrap pt-3">
                <Btn href="tel:+212600912813" light>{c.call}</Btn>
                <Btn href="https://instagram.com/maisonmoka___">{c.instagram}</Btn>
              </div>
            </div>
          </div>
        </div>
      </section>

      <footer className="text-center text-muted py-9 px-5 border-t border-[rgba(38,23,16,0.12)]">
        {c.footer}
      </footer>
    </div>
  );
}

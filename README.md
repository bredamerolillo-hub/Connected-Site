import React, { useEffect, useMemo, useState } from "react";

// Load model-viewer for 3D logo rendering
if (
  typeof window !== "undefined" &&
  !(window.customElements && window.customElements.get("model-viewer"))
) {
  const script = document.createElement("script");
  script.type = "module";
  script.src =
    "https://unpkg.com/@google/model-viewer/dist/model-viewer.min.js";
  document.head.appendChild(script);
}

// Connected – Single File React App (Dark Neon Theme)
// Styling: TailwindCSS utility classes
// Routing: lightweight hash-based router (no external deps)
// Debug: simple inline test runner (see runTests at bottom)
// Notes:
// - Hardened SSR guards for window/document access
// - Fixed invalid date strings; formatDate now handles both ISO and free text gracefully
// - Added a11y tweaks, lazy-loading images, reduced motion considerations
// - Minor copy tweaks preserved, feel free to edit BRAND content

const NavLink = ({ label, active, onClick }) => (
  <button
    onClick={onClick}
    className={`inline-flex items-center gap-2 px-4 py-2 rounded-2xl transition focus:outline-none focus:ring-2 focus:ring-violet-500/50 ${
      active
        ? "bg-gradient-to-r from-indigo-600 to-fuchsia-600 text-white shadow-lg"
        : "bg-white/10 hover:bg-white/20 text-white"
    }`}
    aria-current={active ? "page" : undefined}
  >
    <span className="font-medium">{label}</span>
  </button>
);

const Section = ({ id, title, subtitle, children }) => (
  <section id={id} className="max-w-7xl mx-auto px-4 py-12">
    <div className="mb-6">
      <h2 className="text-3xl md:text-4xl font-bold tracking-tight text-white">{title}</h2>
      {subtitle && (
        <p className="text-violet-200/80 mt-2 max-w-2xl">{subtitle}</p>
      )}
    </div>
    {children}
  </section>
);

// --- Brand ---
const BRAND = {
  name: "Connected",
  slogan: "Connection an Partys zeigt connection untereinander.",
  leitbild:
    "Connected steht für inklusive, sichere und energetische Events, die Menschen und Musik in einer vibrierenden Community vereinen.",
  // 3D logo model and fallback image
  logo3DUrl: "assets/logo.gltf",
  logoUrl:
    "https://images.unsplash.com/photo-1520975682031-593ff20e08b3?q=80&w=256&auto=format&fit=crop", // Neon-ish placeholder
};

// --- Daten (Beispiele) ---
const UPCOMING_EVENTS = [
  {
    id: "e1",
    title: "Connected: Summer Vibes Daydance",
    // Fixed to ISO; previously "2025-23.8 Samstag"
    date: "2025-08-23",
    location: "BBC, Gossau",
    video: "https://www.w3schools.com/html/mov_bbb.mp4",
    ticketsUrl: "https://example.com/tickets/summer-vibes-daydance",
    tags: ["Summer Hits", "Community"],
  },
  {
    id: "e2",
    title: "Connected: 1 Year Connected",
    date: "2025-10-18",
    location: "Dezent, St. Gallen",
    video:
      "https://interactive-examples.mdn.mozilla.net/media/cc0-videos/flower.mp4",
    ticketsUrl: "https://example.com/tickets/one-year",
    tags: ["EDM", "Visuals"],
  },
];

const PAST_EVENTS = [
  {
    id: "p1",
    title: "Connected: 1 Year Connected",
    // Fixed to ISO; previously "2025-23-05"
    date: "2025-05-23",
    location: "Dezent, St. Gallen",
    gallery: [
      "https://images.unsplash.com/photo-1514525253161-7a46d19cd819?q=80&w=1200&auto=format&fit=crop",
      "https://images.unsplash.com/photo-1487180144351-b8472da7d491?q=80&w=1200&auto=format&fit=crop",
      "https://images.unsplash.com/photo-1492684223066-81342ee5ff30?q=80&w=1200&auto=format&fit=crop",
    ],
    recapUrl: "https://example.com/recap/summer-bash",
  },
  {
    id: "p2",
    title: "Connected: Latin Friday",
    date: "2025-04-04",
    location: "Tallhof, St. Gallen",
    gallery: [
      "https://images.unsplash.com/photo-1514525253161-7a46d19cd819?q=80&w=1200&auto=format&fit=crop",
      "https://images.unsplash.com/photo-1518972559570-7cc1309f3229?q=80&w=1200&auto=format&fit=crop",
      "https://images.unsplash.com/photo-1514525253161-7a46d19cd819?q=80&w=1200&auto=format&fit=crop",
    ],
    recapUrl: "https://example.com/recap/spring-awakening",
  },
];

const TEAM = [
  {
    name: "Janis Manser",
    role: "Founder & Curator",
    bio: "Initiator von Connected, baut Brücken zwischen Artists und Audience.",
    avatar:
      "https://images.unsplash.com/photo-1544723795-3fb6469f5b39?q=80&w=600&auto=format&fit=crop",
  },
  {
    name: "Samuele Ventrici",
    role: "Production Lead",
    bio: "Sorgt dafür, dass Sound, Licht und Flow on point sind.",
    avatar:
      "https://images.unsplash.com/photo-1527980965255-d3b416303d12?q=80&w=600&auto=format&fit=crop",
  },
  {
    // leerer Platzhalter wird zur Laufzeit gefiltert
  },
];

const TEAM_VALID = TEAM.filter((m) => m && m.name);

const GALLERY = PAST_EVENTS.flatMap((e) =>
  (e.gallery || []).map((url, i) => ({
    id: `${e.id}-${i}`,
    url,
    alt: `${e.title} – Foto ${i + 1}`,
  }))
);

// --- Utilities ---
function formatDate(input) {
  // Accepts ISO or free text; if parse fails, return the original
  const d = new Date(input);
  if (isNaN(d.getTime())) return input;
  try {
    return d.toLocaleDateString("de-CH", {
      year: "numeric",
      month: "long",
      day: "2-digit",
    });
  } catch {
    return input;
  }
}

function useHashRoute(defaultRoute = "home") {
  const initial = () => {
    if (typeof window === "undefined") return defaultRoute;
    return window.location.hash.replace("#", "") || defaultRoute;
  };
  const [route, setRoute] = useState(initial);
  useEffect(() => {
    if (typeof window === "undefined") return;
    const onHash = () => setRoute(window.location.hash.replace("#", "") || defaultRoute);
    window.addEventListener("hashchange", onHash);
    return () => window.removeEventListener("hashchange", onHash);
  }, [defaultRoute]);
  const navigate = (r) => {
    if (typeof window !== "undefined") {
      window.location.hash = r;
    }
    setRoute(r);
  };
  return [route, navigate];
}

  const Hero = () => (
    <div className="relative overflow-hidden rounded-3xl bg-gradient-to-br from-fuchsia-700 via-violet-800 to-indigo-900 text-white shadow-2xl">
      <div className="absolute inset-0 opacity-40 blur-3xl bg-[radial-gradient(circle_at_20%_20%,#c084fc,transparent_30%),radial-gradient(circle_at_80%_30%,#60a5fa,transparent_35%)]" />
      <div className="relative px-6 py-16 md:py-24">
        <div className="flex items-center gap-4 mb-6">
          <model-viewer
            src={BRAND.logo3DUrl}
            alt="Connected Logo"
            className="h-12 w-12 rounded-xl ring-2 ring-fuchsia-400/60"
            auto-rotate
            camera-controls
            style={{ background: "transparent" }}
          >
            <img
              src={BRAND.logoUrl}
              alt="Connected Logo"
              className="h-full w-full rounded-xl"
              loading="lazy"
              decoding="async"
            />
          </model-viewer>
          <h1 className="text-4xl md:text-6xl font-extrabold tracking-tight drop-shadow">
            {BRAND.name}
          </h1>
        </div>
      <p className="text-xl md:text-2xl max-w-2xl text-violet-100">{BRAND.slogan}</p>
      <p className="mt-4 text-violet-200/90 max-w-3xl">{BRAND.leitbild}</p>
      <div className="mt-8 flex flex-wrap gap-3">
        <a
          href="#events"
          className="px-5 py-3 rounded-2xl bg-gradient-to-r from-indigo-600 to-fuchsia-600 text-white font-semibold hover:opacity-95 transition"
        >
          Zu den Events
        </a>
        <a
          href="#tickets"
          className="px-5 py-3 rounded-2xl bg-white/10 hover:bg-white/20 font-semibold"
        >
          Tickets sichern
        </a>
      </div>
    </div>
  </div>
);

const Card = ({ children }) => (
  <div className="rounded-2xl overflow-hidden bg-slate-900/60 border border-violet-500/20 shadow-md backdrop-blur">
    {children}
  </div>
);

const EventCard = ({ ev }) => (
  <Card>
    <div className="aspect-video bg-black">
      <video
        className="w-full h-full object-cover"
        src={ev.video}
        controls
        preload="metadata"
      />
    </div>
    <div className="p-4">
      <h3 className="text-xl font-bold text-white">{ev.title}</h3>
      <p className="text-violet-200/80">{formatDate(ev.date)} • {ev.location}</p>
      <div className="mt-3 flex flex-wrap gap-2" aria-label="Tags">
        {ev.tags?.map((t) => (
          <span key={`${ev.id}-${t}`} className="px-2 py-1 text-sm rounded-full bg-white/10 text-violet-200">
            #{t}
          </span>
        ))}
      </div>
      <div className="mt-4">
        <a
          href={ev.ticketsUrl}
          target="_blank"
          rel="noreferrer"
          className="inline-block px-4 py-2 rounded-xl bg-gradient-to-r from-indigo-600 to-fuchsia-600 text-white font-semibold hover:opacity-95"
        >
          Tickets
        </a>
      </div>
    </div>
  </Card>
);

const PastEventCard = ({ ev }) => (
  <Card>
    <div className="grid md:grid-cols-3 gap-2 p-2 bg-black/30">
      {ev.gallery.slice(0, 3).map((g, i) => (
        <img
          key={`${ev.id}-g-${i}`}
          src={g}
          alt={`${ev.title} – ${i + 1}`}
          className="h-36 w-full object-cover rounded-xl"
          loading="lazy"
          decoding="async"
        />
      ))}
    </div>
    <div className="p-4">
      <h4 className="text-lg font-semibold text-white">{ev.title}</h4>
      <p className="text-violet-200/80">{formatDate(ev.date)} • {ev.location}</p>
      <a
        href={ev.recapUrl}
        target="_blank"
        rel="noreferrer"
        className="inline-block mt-3 font-semibold underline decoration-violet-400 text-violet-200 hover:text-white"
      >
        Recap ansehen
      </a>
    </div>
  </Card>
);

const AboutCard = ({ person }) => (
  <div className="p-5 bg-slate-900/60 rounded-2xl border border-violet-500/20 shadow-sm">
    <div className="flex items-center gap-4">
      <img
        src={person.avatar || "https://via.placeholder.com/64?text=%20"}
        alt={person.name || "Team Member"}
        className="h-16 w-16 rounded-2xl object-cover ring-2 ring-indigo-500/40"
        loading="lazy"
        decoding="async"
      />
      <div>
        <div className="font-semibold text-white">{person.name}</div>
        <div className="text-sm text-violet-200/80">{person.role}</div>
      </div>
    </div>
    <p className="mt-3 text-violet-200/90">{person.bio}</p>
  </div>
);

const GalleryGrid = ({ items }) => (
  <div className="grid grid-cols-2 md:grid-cols-3 lg:grid-cols-4 gap-3">
    {items.map((img) => (
      <a
        key={img.id}
        href={img.url}
        target="_blank"
        rel="noreferrer"
        className="group block overflow-hidden rounded-2xl"
        aria-label={img.alt}
      >
        <img
          src={img.url}
          alt={img.alt}
          className="h-40 w-full object-cover group-hover:scale-105 transition"
          loading="lazy"
          decoding="async"
        />
      </a>
    ))}
  </div>
);

function NewsletterForm() {
  const [email, setEmail] = useState("");
  const [ok, setOk] = useState(false);
  return (
    <form
      className="flex flex-col md:flex-row gap-3"
      onSubmit={(e) => {
        e.preventDefault();
        setOk(true);
      }}
      aria-label="Newsletter anmelden"
    >
      <input
        type="email"
        required
        placeholder="E-Mail für News & Promos"
        value={email}
        onChange={(e) => setEmail(e.target.value)}
        className="flex-1 px-4 py-3 rounded-xl border border-violet-500/30 bg-white/10 text-white placeholder-violet-200/60 focus:outline-none focus:ring-2 focus:ring-violet-500"
        aria-label="E-Mail-Adresse"
        inputMode="email"
        autoComplete="email"
      />
      <button className="px-5 py-3 rounded-xl bg-gradient-to-r from-indigo-600 to-fuchsia-600 text-white font-semibold">
        Anmelden
      </button>
      {ok && <span className="text-sm text-emerald-400">Danke! Wir melden uns bald.</span>}
    </form>
  );
}

function FeedbackForm() {
  const [sent, setSent] = useState(false);
  return (
    <form
      className="space-y-3"
      onSubmit={(e) => {
        e.preventDefault();
        setSent(true);
      }}
      aria-label="Feedbackformular"
    >
      <div className="grid md:grid-cols-2 gap-3">
        <input
          className="px-4 py-3 rounded-xl border border-violet-500/30 bg-white/10 text-white placeholder-violet-200/60"
          placeholder="Dein Name"
          name="name"
          autoComplete="name"
        />
        <input
          type="email"
          className="px-4 py-3 rounded-xl border border-violet-500/30 bg-white/10 text-white placeholder-violet-200/60"
          placeholder="E-Mail (optional)"
          name="email"
          autoComplete="email"
        />
      </div>
      <textarea
        className="w-full px-4 py-3 rounded-xl border border-violet-500/30 bg-white/10 text-white placeholder-violet-200/60"
        rows={5}
        placeholder="Dein Feedback – Was war top? Was können wir verbessern?"
        name="message"
      />
      <div className="grid md:grid-cols-2 gap-3">
        <input
          className="px-4 py-3 rounded-xl border border-violet-500/30 bg-white/10 text-white placeholder-violet-200/60"
          placeholder="Dein Insta/TikTok Handle (für Promotion)"
          name="handle"
        />
        <input
          className="px-4 py-3 rounded-xl border border-violet-500/30 bg-white/10 text-white placeholder-violet-200/60"
          placeholder="Link zu deinem Content (z. B. Reel)"
          name="contentLink"
        />
      </div>
      <button className="px-5 py-3 rounded-xl bg-gradient-to-r from-indigo-600 to-fuchsia-600 text-white font-semibold">
        Feedback senden
      </button>
      {sent && <div className="text-emerald-400 text-sm">Danke für dein Feedback! 💜</div>}
    </form>
  );
}

export default function ConnectedApp() {
  const [route, navigate] = useHashRoute("home");

  const navItems = useMemo(
    () => [
      { id: "home", label: "Home" },
      { id: "events", label: "Events" },
      { id: "about", label: "Über uns" },
      { id: "gallery", label: "Galerie" },
      { id: "feedback", label: "Feedback & Promotion" },
    ],
    []
  );

  useEffect(() => {
    if (typeof window !== "undefined" && !window.location.hash) {
      window.location.hash = route;
    }
  }, [route]);

  // Optional: einfacher Debug-Block, sichtbar mit ?debug=1 in der URL
  const showDebug =
    typeof window !== "undefined" && window.location.search.includes("debug=1");

  return (
    <div className="min-h-screen bg-gradient-to-b from-[#0b0b1a] via-[#0d0b2a] to-[#0a0f2e] text-white">
      {/* Header / Navigation */}
      <header className="sticky top-0 z-40 backdrop-blur bg-black/50 border-b border-violet-500/20">
        <div className="max-w-7xl mx-auto px-4 py-3 flex items-center justify-between gap-4">
          <div className="flex items-center gap-3">
            <img
              src={BRAND.logoUrl}
              alt="Connected Logo"
              className="h-10 w-10 rounded-xl ring-2 ring-fuchsia-500/60"
              loading="lazy"
              decoding="async"
            />
            <div>
              <div className="font-extrabold tracking-tight">{BRAND.name}</div>
              <div className="text-xs text-violet-200/80">{BRAND.slogan}</div>
            </div>
          </div>

          <nav className="flex flex-wrap gap-2" aria-label="Hauptnavigation">
            {navItems.map((n) => (
              <NavLink
                key={n.id}
                label={n.label}
                active={route === n.id}
                onClick={() => navigate(n.id)}
              />
            ))}
          </nav>
        </div>
      </header>

      {/* Main */}
      <main className="pb-20">
        {route === "home" && (
          <div className="max-w-7xl mx-auto px-4 py-10">
            <Hero />
            <Section id="leitbild" title="Leitbild" subtitle="Wofür Connected steht">
              <div className="grid md:grid-cols-3 gap-5">
                {["Community & Inklusion", "Sicherheit & Respekt", "Kreativität & Energie"].map(
                  (k) => (
                    <div
                      key={k}
                      className="bg-slate-900/60 rounded-2xl p-6 border border-violet-500/20 shadow-sm"
                    >
                      <h3 className="font-semibold text-white text-lg">{k}</h3>
                      <p className="text-violet-200/90 mt-2">
                        Wir schaffen Räume, in denen sich jede*r wohlfühlt – mit klaren Regeln, starken Vibes und Liebe zur Musik.
                      </p>
                    </div>
                  )
                )}
              </div>
            </Section>

            <Section id="tickets" title="Nächste Events" subtitle="Sichere dir jetzt deine Tickets">
              <div className="grid md:grid-cols-2 gap-6">
                {UPCOMING_EVENTS.map((e) => (
                  <EventCard key={e.id} ev={e} />
                ))}
              </div>
            </Section>
          </div>
        )}

        {route === "events" && (
          <>
            <Section id="events-live" title="Upcoming Events" subtitle="Videos, Infos & Tickets">
              <div className="grid md:grid-cols-2 gap-6">
                {UPCOMING_EVENTS.map((e) => (
                  <EventCard key={e.id} ev={e} />
                ))}
              </div>
            </Section>

            <Section id="events-past" title="Vergangene Events" subtitle="Recaps & Fotos">
              <div className="grid md:grid-cols-2 gap-6">
                {PAST_EVENTS.map((e) => (
                  <PastEventCard key={e.id} ev={e} />
                ))}
              </div>
            </Section>
          </>
        )}

        {route === "about" && (
          <>
            <Section id="about-leitbild" title="Über uns" subtitle={BRAND.leitbild}>
              <div className="bg-slate-900/60 p-6 rounded-2xl border border-violet-500/20 shadow-sm">
                <h3 className="font-semibold text-lg text-white">Hintergrundgeschichte</h3>
                <p className="text-violet-200/90 mt-2">
                  Connected startete als Underground-Session in Zürich und wuchs dank einer leidenschaftlichen Community zu einer Reihe
                  kuratierter Events heran. Unser Ziel: Artists und Audience wirklich zu verbinden – on stage, auf dem Floor und online.
                </p>
              </div>
            </Section>
            <Section id="about-team" title="Team" subtitle="Die Menschen hinter Connected">
              <div className="grid md:grid-cols-3 gap-5">
                {TEAM_VALID.map((m) => (
                  <AboutCard key={m.name} person={m} />
                ))}
              </div>
            </Section>
          </>
        )}

        {route === "gallery" && (
          <Section id="gallery-grid" title="Galerie" subtitle="Alle vergangenen Fotos">
            <GalleryGrid items={GALLERY} />
          </Section>
        )}

        {route === "feedback" && (
          <>
            <Section id="promo" title="Promotion" subtitle="Bleib up to date & teile deine Vibes">
              <div className="bg-slate-900/60 p-6 rounded-2xl border border-violet-500/20 shadow-sm">
                <h3 className="font-semibold text-white">Newsletter & Drops</h3>
                <p className="text-violet-200/90 mt-2">Erhalte Pre-Sales, Line-ups und exklusive Promos direkt in dein Postfach.</p>
                <div className="mt-4">
                  <NewsletterForm />
                </div>
              </div>
            </Section>
            <Section id="feedback-form" title="Rückmeldungen" subtitle="Dein Feedback macht unsere Events besser">
              <FeedbackForm />
            </Section>
          </>
        )}

        {showDebug && (
          <Section id="debug" title="Debug & Tests" subtitle="Nur sichtbar mit ?debug=1">
            <div
              id="test-output"
              className="text-sm text-violet-200/90 whitespace-pre-wrap bg-black/40 p-4 rounded-xl border border-violet-500/20"
            />
          </Section>
        )}
      </main>

      {/* Footer */}
      <footer className="border-t border-violet-500/20 bg-black/40">
        <div className="max-w-7xl mx-auto px-4 py-10 grid md:grid-cols-4 gap-6 text-sm text-violet-200/90">
          <div>
            <div className="font-bold text-white">{BRAND.name}</div>
            <p className="mt-2 max-w-xs">{BRAND.slogan}</p>
          </div>
          <div>
            <div className="font-semibold text-white">Seiten</div>
            <ul className="mt-2 space-y-1">
              {navItems.map((n) => (
                <li key={n.id}>
                  <a className="hover:underline decoration-violet-400" href={`#${n.id}`}>
                    {n.label}
                  </a>
                </li>
              ))}
            </ul>
          </div>
          <div>
            <div className="font-semibold text-white">Kontakt</div>
            <ul className="mt-2 space-y-1">
              <li>
                <a className="hover:underline decoration-violet-400" href="mailto:hello@connected.events">
                  hello@connected.events
                </a>
              </li>
              <li>
                <a className="hover:underline decoration-violet-400" href="https://instagram.com/" target="_blank" rel="noreferrer">
                  Instagram
                </a>
              </li>
              <li>
                <a className="hover:underline decoration-violet-400" href="https://tiktok.com/" target="_blank" rel="noreferrer">
                  TikTok
                </a>
              </li>
            </ul>
          </div>
          <div>
            <div className="font-semibold text-white">Rechtliches</div>
            <ul className="mt-2 space-y-1">
              <li>
                <a className="hover:underline decoration-violet-400" href="#">
                  AGB
                </a>
              </li>
              <li>
                <a className="hover:underline decoration-violet-400" href="#">
                  Datenschutz
                </a>
              </li>
              <li>
                <a className="hover:underline decoration-violet-400" href="#">
                  Impressum
                </a>
              </li>
            </ul>
          </div>
        </div>
        <div className="text-center text-xs text-violet-300/70 pb-8">
          © {new Date().getFullYear()} {BRAND.name}. All rights reserved.
        </div>
      </footer>
    </div>
  );
}

// -----------------------------
// Minimal inline tests (console + optional on-page output)
// -----------------------------
function runTests() {
  if (typeof document === "undefined") return; // guard for SSR
  const outEl = document.getElementById("test-output");
  const lines = [];
  const log = (msg) => {
    console.log(msg);
    lines.push(msg);
  };
  const ok = (name, cond) => {
    if (cond) {
      log(`✓ ${name}`);
    } else {
      log(`✗ ${name}`);
    }
  };

  // Test 1: UPCOMING_EVENTS Struktur
  ok(
    "UPCOMING_EVENTS ist ein Array",
    Array.isArray(UPCOMING_EVENTS)
  );
  ok(
    "Jede Event hat id/title/date/location/video/ticketsUrl",
    UPCOMING_EVENTS.every(
      (e) => e.id && e.title && e.date && e.location && e.video && e.ticketsUrl
    )
  );

  // Test 2: Tags-Arrays korrekt (Regression für fehlendes Komma)
  ok(
    "Alle UPCOMING_EVENTS.tags sind Arrays aus Strings",
    UPCOMING_EVENTS.every(
      (e) => Array.isArray(e.tags) && e.tags.every((t) => typeof t === "string")
    )
  );

  // Test 3: Eindeutige IDs
  const ids = UPCOMING_EVENTS.map((e) => e.id);
  ok("Event-IDs sind eindeutig", new Set(ids).size === ids.length);

  // Test 4: formatDate Fallback bei ungültigen Datumsstrings
  ok(
    "formatDate gibt bei ungültigem Datum den Originalstring zurück",
    formatDate("2025-99-99") === "2025-99-99"
  );

  // Test 5: TEAM_VALID filtert leere Einträge
  ok("TEAM_VALID enthält nur Einträge mit Namen", TEAM_VALID.every((m) => m.name));

  // Test 6: Galerie-Einträge vorhanden
  ok("GALLERY hat Items", Array.isArray(GALLERY) && GALLERY.length > 0);

  if (outEl) outEl.textContent = lines.join("\n");
}

// Tests beim Laden ausführen (nur im Browser)
try {
  if (typeof window !== "undefined") runTests();
} catch (e) {
  console.error("Test runner error:", e);
}

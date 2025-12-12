import { useState, useEffect } from "react";
import { Home, Users, MessageCircle, User } from "lucide-react";

export default function StartseiteAnimiert() {
  const [selectedMenu, setSelectedMenu] = useState("home");
  const [selectedHobby, setSelectedHobby] = useState(null);
  const [activities, setActivities] = useState([]);
  const [animateCards, setAnimateCards] = useState(false);

  const hobbies = [
    { name: "Musik", icon: "🎵" },
    { name: "Kochen", icon: "🍳" },
    { name: "Spiele", icon: "🎮" },
    { name: "Fitness", icon: "🏋️‍♂️" },
    { name: "Kunst", icon: "🎨" },
  ];

  // Demo-Daten
  useEffect(() => {
    const fakeActivities = [
      { title: "Gitarre lernen Challenge", hobby: "Musik", participants: ["alice@example.com"], team: ["bob@example.com"] },
      { title: "5-Minuten-Rezept Tutorial", hobby: "Kochen", participants: ["charlie@example.com"], team: [] },
      { title: "Mini-Game Wettbewerb", hobby: "Spiele", participants: ["alice@example.com"], team: [] },
      { title: "Yoga Morgenroutine", hobby: "Fitness", participants: [], team: [] },
      { title: "Digital Painting Tutorial", hobby: "Kunst", participants: ["eve@example.com"], team: ["eve@example.com"] },
    ];
    setActivities(fakeActivities);
    setTimeout(() => setAnimateCards(true), 200); // Animation Cards
  }, []);

  const menuItems = [
    { key: "home", label: "Home", icon: <Home size={18}/> },
    { key: "teams", label: "Teams", icon: <Users size={18}/> },
    { key: "chat", label: "Chat", icon: <MessageCircle size={18}/> },
    { key: "profil", label: "Profil", icon: <User size={18}/> }
  ];

  const filteredActivities = selectedHobby
    ? activities.filter(a => a.hobby === selectedHobby)
    : activities;

  return (
    <div className="flex flex-col min-h-screen bg-gradient-to-r from-purple-50 to-purple-100 font-sans">

      {/* Hero */}
      <header className="bg-purple-600 text-white p-12 text-center">
        <h1 className="text-4xl font-bold mb-4 animate-fade-slide">HobbyCafé</h1>
        <p className="text-lg max-w-2xl mx-auto animate-fade-slide delay-200">
          Entdecke neue Freundschaften, teile deine Hobbys und wachse gemeinsam mit anderen – egal ob ähnliche oder unterschiedliche Interessen.
          Interaktive Challenges, Tutorials und Mini-Wettbewerbe halten dich motiviert und fördern deine persönliche Entwicklung.
        </p>
      </header>

      {/* Über uns */}
      <section className="p-12 bg-white">
        <h2 className="text-3xl font-bold text-gray-800 mb-4 animate-fade-slide delay-400">Über uns</h2>
        <p className="text-gray-700 mb-4 animate-fade-slide delay-500">
          HobbyCafé ist dein virtueller Treffpunkt, um Freundschaften zu schließen, soziale Kontakte zu pflegen und deine Hobbys gemeinsam mit anderen zu erleben – unabhängig von den Interessen.
        </p>
        <p className="text-gray-700 mb-2 animate-fade-slide delay-600">
          Interaktive Räume für Musik, Kochen, Spiele, Fitness und Kunst bringen dich in Kontakt mit Gleichgesinnten. KI-Moderatoren schlagen passende Aktivitäten vor, damit du motiviert bleibst.
        </p>
        <p className="text-gray-700 animate-fade-slide delay-700">
          Tutorials, Mini-Wettbewerbe und kreative Aufgaben fördern deine Zielstrebigkeit, Lernbereitschaft und persönliche Weiterentwicklung.
        </p>
      </section>

      {/* Demo-Dashboard */}
      <section className="p-12 bg-gray-50">
        <h2 className="text-3xl font-bold text-gray-800 mb-6 text-center animate-fade-slide delay-800">Interaktive Vorschau</h2>
        <div className="flex flex-col md:flex-row gap-6">
          {/* Sidebar */}
          <aside className="w-full md:w-64 bg-white shadow-lg p-6 flex flex-col animate-fade-slide delay-900">
            <h1 className="text-2xl font-bold text-purple-600 mb-6">HobbyCafé</h1>
            <nav className="flex flex-col gap-3 mb-auto">
              {menuItems.map(item => (
                <button
                  key={item.key}
                  onClick={() => setSelectedMenu(item.key)}
                  className={`flex items-center gap-2 p-3 rounded-lg transition-colors duration-200 text-gray-700 hover:bg-purple-100 ${selectedMenu === item.key ? "bg-purple-200 font-semibold" : ""}`}
                >
                  {item.icon} {item.label}
                </button>
              ))}
            </nav>
          </aside>

          {/* Main Demo Content */}
          <main className="flex-1 grid md:grid-cols-2 lg:grid-cols-3 gap-6">
            {filteredActivities.map((act, idx) => (
              <div
                key={act.title}
                className={`bg-white rounded-2xl shadow-md p-5 flex flex-col transform hover:scale-105 transition-all duration-500 ${animateCards ? "translate-y-0 opacity-100" : "translate-y-10 opacity-0"}`}
                style={{ transitionDelay: `${idx * 100}ms` }}
              >
                <h4 className="font-bold text-lg mb-2">{act.title}</h4>
                <p className="text-gray-600 mb-1">Teilnehmer: {act.participants.length}</p>
                <p className="text-gray-600 mb-3">Team: {act.team.length > 0 ? act.team.join(", ") : "Noch niemand"}</p>
                <button
                  className="mt-auto bg-purple-600 text-white py-2 rounded hover:bg-purple-700 transition transform hover:scale-105"
                  onClick={() => {
                    act.participants.push("Demo-Nutzer"); // Demo-Teilnahme
                    setActivities([...activities]);
                  }}
                >
                  Teilnehmen
                </button>
              </div>
            ))}
          </main>
        </div>
      </section>

      {/* Footer */}
      <footer className="mt-12 text-center text-gray-500 p-6 animate-fade-slide delay-1000">
        © 2025 HobbyCafé – Gegründet von <strong>Nico Soldatenko</strong>
      </footer>

      {/* Tailwind Animationen */}
      <style jsx>{`
        .animate-fade-slide {
          opacity: 0;
          transform: translateY(20px);
          animation: fadeSlide 0.8s forwards;
        }
        .animate-fade-slide.delay-200 { animation-delay: 0.2s; }
        .animate-fade-slide.delay-400 { animation-delay: 0.4s; }
        .animate-fade-slide.delay-500 { animation-delay: 0.5s; }
        .animate-fade-slide.delay-600 { animation-delay: 0.6s; }
        .animate-fade-slide.delay-700 { animation-delay: 0.7s; }
        .animate-fade-slide.delay-800 { animation-delay: 0.8s; }
        .animate-fade-slide.delay-900 { animation-delay: 0.9s; }
        .animate-fade-slide.delay-1000 { animation-delay: 1s; }

        @keyframes fadeSlide {
          to {
            opacity: 1;
            transform: translateY(0);
          }
        }
      `}</style>
    </div>
  );
}

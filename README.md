# WEBSITE
Wowowo
export default function TopSteam() {
  const games = [
    { title: "Counter-Strike 2", price: "Free to Play", img: "https://cdn.cloudflare.steamstatic.com/steam/apps/730/header.jpg" },
    { title: "Baldur's Gate 3", price: "Rp 749.999", img: "https://cdn.cloudflare.steamstatic.com/steam/apps/1086940/header.jpg" },
    { title: "Elden Ring", price: "Rp 599.999", img: "https://cdn.cloudflare.steamstatic.com/steam/apps/1245620/header.jpg" },
  ];

  return (
    <div className="min-h-screen bg-gray-900 text-white p-6">
      <h1 className="text-3xl font-bold mb-6">🔥 Top Games Steam</h1>
      <div className="grid md:grid-cols-3 gap-6">
        {games.map((game, idx) => (
          <div key={idx} className="bg-gray-800 rounded-2xl shadow-lg overflow-hidden">
            <img src={game.img} alt={game.title} className="w-full h-40 object-cover" />
            <div className="p-4">
              <h2 className="text-lg font-semibold">{game.title}</h2>
              <p className="text-green-400">{game.price}</p>
              <button className="mt-3 bg-blue-600 hover:bg-blue-700 px-4 py-2 rounded-lg">
                View on Steam
              </button>
            </div>
          </div>
        ))}
      </div>
    </div>
  );
}
import { useEffect, useState } from "react";

export default function TopSteam() {
  const [games, setGames] = useState([]);

  useEffect(() => {
    // Ambil data top sellers Steam
    fetch("https://store.steampowered.com/api/topsellers?cc=us")
      .then((res) => res.json())
      .then((data) => {
        setGames(data.items || []);
      })
      .catch((err) => console.error(err));
  }, []);

  return (
    <div className="min-h-screen bg-gray-900 text-white p-6">
      <h1 className="text-3xl font-bold mb-6">🔥 Top Games Steam (Live)</h1>
      <div className="grid md:grid-cols-3 gap-6">
        {games.length === 0 ? (
          <p>Loading...</p>
        ) : (
          games.map((game, idx) => (
            <div
              key={idx}
              className="bg-gray-800 rounded-2xl shadow-lg overflow-hidden"
            >
              <img
                src={game.small_capsule_image}
                alt={game.name}
                className="w-full h-40 object-cover"
              />
              <div className="p-4">
                <h2 className="text-lg font-semibold">{game.name}</h2>
                <p className="text-green-400">
                  {game.final_price === 0
                    ? "Free to Play"
                    : `$${(game.final_price / 100).toFixed(2)}`}
                </p>
                <a
                  href={`https://store.steampowered.com/app/${game.id}`}
                  target="_blank"
                  rel="noreferrer"
                  className="inline-block mt-3 bg-blue-600 hover:bg-blue-700 px-4 py-2 rounded-lg"
                >
                  View on Steam
                </a>
              </div>
            </div>
          ))
        )}
      </div>
    </div>
  );
}

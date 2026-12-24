William Burgeson's Github Pages Sites

[Airports AI](https://williamburgeson.github.io/airports-ai/) (repo at [https://github.com/williamBurgeson/airports-ai](https://github.com/williamBurgeson/airports-ai))

Ask questions about the world's airports in plain English, such as "the five closest airports to Ankara" or "the most southerly airport in Africa", and watch an AI answer them live by calling tools through an MCP server, with the airports it found listed beneath its answer. The browser version is a Blazor WebAssembly app; the same Blazor UI also runs in a .NET MAUI Blazor Hybrid app, alongside a native XAML MAUI app, for Windows and Android, all over one shared, tested client library.

Behind it is an ASP.NET Core API on Render, built in an onion architecture: a REST API, an MCP server offering the airport tools to any AI assistant, and an AI host (Microsoft.Extensions.AI with Gemini) that streams each step of the answer as it happens. Users' permissions carry through to the data via on-behalf-of token exchange, so the AI can only do what the user can. The AI runs on a free daily allowance shared by everyone, so the first question after a quiet spell can take up to a minute while the server wakes, and please keep to a few questions.

Built with Claude Code as an AI pair programmer, in small reviewed increments. More information in the readme in the repo.

[charter-flights-react](https://williamburgeson.github.io/charter-flights-react/) (repo at [https://github.com/williamBurgeson/charter-flights-react](https://github.com/williamBurgeson/charter-flights-react))

This vite template based react app is designed to model a modern react app of moderate complexity to show upcoming charter flights as well as the ability to select airports all over the world using a leaflet driven map. Note the Airports AI app was based on the functionality in this one.

This app allows the user to search for airports throughout the world using either a zoomable world map (based on Leaflet); based on nearest airports to a point, or by continent and country. You can also book a flight, using the same components. To simplify the application logic you actually book the entire plane as a charter flight. Imagine having the resources to do that... imagine where you could fly to in the world! And it won't cost a penny. We've already seeded some flights into the system for you. Don't worry: they're not real flights, just generated with weighted randomness on the client. Refresh the browser and they're gone, and a new set of flights will have been generated.

I have just added an awesome animation to the  app: you can go there from any flight, and watch an animation of the flight from depart to destination, with daylight hours calculated based on the flight times and the time of day and year. This uses MapLibre and three.js.

It uses MUI controls to give a Google Material look and feel. There's no store at the moment. We might add that later.

More information in the readme in the repo

[.NET Numeric BitPrinter](https://williamburgeson.github.io/DotNetNumericBitPrinter/) (repo at [https://github.com/williamBurgeson/DotNetNumericBitPrinter](https://github.com/williamBurgeson/DotNetNumericBitPrinter))

This Blazor WASM client app allows the user to see the binary and hex representation of values for the basic C#.NET numeric types (int, float, double, decimal, ushort etc)

[los-pollos-locos](https://los-pollos-locos.vercel.app/) (repo at [https://github.com/williamBurgeson/los-pollos-locos](https://github.com/williamBurgeson/los-pollos-locos))

A sample fictional site for a fried chicken takeaway by the name of Los Pollos Locos. Built using nextjs, with server rendered components and client components, and fully responsive down to screen widths below 400px. Supports translation between English, French and Dutch (but sadly not Spanish at this time, however requests can be entertained). Watch out for those Mad Chickens!

More exciting demo sites/apps coming soon...

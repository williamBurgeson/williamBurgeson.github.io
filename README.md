William Burgeson's Github Pages Sites

[Airports AI](https://williamburgeson.github.io/airports-ai/) (repo at [https://github.com/williamBurgeson/airports-ai](https://github.com/williamBurgeson/airports-ai))

Ask questions about the world's airports in plain English, such as "the five closest airports to Ankara" or "the most southerly airport in Africa", and watch an AI answer them live by calling tools through an MCP server, with the airports it found listed beneath its answer. The browser version is a Blazor WebAssembly app; the same Blazor UI also runs in a .NET MAUI Blazor Hybrid app, alongside a native XAML MAUI app, for Windows and Android, all over one shared, tested client library.

Behind it is an ASP.NET Core API on Render, built in an onion architecture: a REST API, an MCP server offering the airport tools to any AI assistant, and an AI host (Microsoft.Extensions.AI with Gemini) that streams each step of the answer as it happens. Users' permissions carry through to the data via on-behalf-of token exchange, so the AI can only do what the user can. The AI runs on a free daily allowance shared by everyone, so the first question after a quiet spell can take up to a minute while the server wakes, and please keep to a few questions.

Built with Claude Code as an AI pair programmer, in small reviewed increments. More information in the readme in the repo.

[charter-flights-react](https://williamburgeson.github.io/charter-flights-react/) (repo at [https://github.com/williamBurgeson/charter-flights-react](https://github.com/williamBurgeson/charter-flights-react))

This vite template based react app is designed to model a modern react app of moderate complexity to show upcoming charter flights as well as the ability to select airports all over the world using a leaflet driven map. Note the Airports AI app was based on the functionality in this one.

This app is an ongoing project; when complete the intention is to allow the user to create and fully search all flights in the system. The conceptual idea is to evoke the functionality of reserving seats on a flight which we are all familiar with, but without the functional complexity of the extra logical layer of airports -> flights -> seats. Imagine yourself wealthy enough to be able to reserve the entire plane, rather than having to select seats on existing flights! Sadly this will remain a fantasy for the user to indulge their own imagination in, while allowing the functionality to pretend to do so...

More information in the readme in the repo

[.NET Numeric BitPrinter](https://williamburgeson.github.io/DotNetNumericBitPrinter/) (repo at [https://github.com/williamBurgeson/DotNetNumericBitPrinter](https://github.com/williamBurgeson/DotNetNumericBitPrinter))

This Blazor WASM client app allows the user to see the binary and hex representation of values for the basic C#.NET numeric types (int, float, double, decimal, ushort etc)

[los-pollos-locos](https://los-pollos-locos.vercel.app/) (repo at [https://github.com/williamBurgeson/los-pollos-locos](https://github.com/williamBurgeson/los-pollos-locos))

A sample fictional site for a fried chicken takeaway by the name of Los Pollos Locos. Built using nextjs, with server rendered components and client components, and fully responsive down to screen widths below 400px. Supports translation between English, French and Dutch (but sadly not Spanish at this time, however requests can be entertained). Watch out for those Mad Chickens!

More exciting demo sites/apps coming soon...

# Motion and feedback

| Event | Default behaviour | Reduced motion |
| --- | --- | --- |
| Select a week or preview tab | Change selection immediately, fade content over 120 ms | Replace immediately |
| Open a comparison dialog | Fade in over 160 ms and move focus inside | Open immediately with the same focus behaviour |
| Scan a document | Show a progress indicator with a text stage such as “Reading page 2 of 3” when known | Keep the stage label and a static indicator |
| Confirm a save | Announce the saved amount and show the updated balance once the server confirms | Same feedback without animation |

Respect the browser's reduced-motion preference. Keep amounts stable while a request is pending. If extraction fails, keep the error and recovery controls visible. Avoid invented progress percentages and animated balance counters.

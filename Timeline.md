# Timeline from the very beginning to v0.5.1
 
All times UTC+3. Sources: the git history of waydland, Hotoe and Hotoe-Wayland, the upload times of release files, and the author's own account of the notes.
 
## July
 
### July 5–15
 
It all begins with Waydland, a dynamic island for Wayland written in C and GTK4. The plan: replace panels like Waybar with a menu you can drive without a mouse. Waydland sits in the top-right corner, takes no screen space away, and shows whatever values you've picked. Applets and a config appear, and on July 15 WebKitGTK turns up in the requirements: expand an applet and it opens a webview.
 
The idea is that applets should be written in a real language, not a configuration language, as is the custom. But there is no suitable language, and no way to offer both a good UI and access to the system. And making anyone learn GTK was not something anyone wanted to do.
 
### July 17
 
The first notes appear, with prototypes of Project N, meant to solve exactly that problem. None of this stage is in git, and the dates of the notes that followed can't be reliably recovered.
 
There were about 18 of them in all, each pushing the ideas further, with the last 3 pulling everything together. Some describe the application's architecture, others compare existing solutions, others work out the API and the philosophy. Even today, those notes are many times longer than the code of the program itself. N's ambitions at the start were far bigger than what Hotoe is now.
 
One of the largest series was dd1–4. The last in the series is the one now called dd2: a sketch of the `navigator.fx*` methods, covering files, widgets, workers, e-push, security and limitations.
 
The idea grows into Fluent-X: applications written in HTML, CSS and JS get system features through `fx`. Hence the name Native Capabilities API. Alongside this, another line of thought is developing: most applications don't need windows at all (the window-centric model). Out of it comes the idea of a new kind of application, one that doesn't depend on a window manager and whose shapes don't have to be rectangles.
 
### July 22–23
 
On the night of July 22 a new repository is created, with a single word in its README: "Ambient-". An hour later it's already "Project N". By evening the project has a name, Hotoe, and the README has become `PHILOSOPHY.md`.
 
At the heart of the philosophy is a quarrel with the window-centric model. Electron, Tauri, GTK, Qt and Flutter all assume that a window manager is in charge of the application. For a browser or an editor that's natural, but a clock in the corner or a floating widget only finds a window in its way. Games got around this long ago: they take a single surface and run the whole interface inside it themselves. The inventory in Minecraft doesn't open in a new window. Hotoe brings the same approach to workspace applications (EWAs).
 
The call for cross-platform support came out of practice. To write the same "desktop" on both a Linux computer and a macOS laptop, the window has to be rendered by ordinary means on macOS, while on Wayland you have to go through the wlr libraries, which means writing different code. Electron, Tauri, Qt and GTK barely support surfaces like these.
 
Hence the attempt to make this new class of applications cross-platform, and for its sake EWAs give up many layers and things like the exclusive zone. Diagrams appear: a Workspace Application (WA) lives alongside the workspace, not inside a window. An EWA (Enhanced WA) is its cross-platform variant: just as games once broke away from applications, EWAs break away from WAs. A whole vocabulary springs up around this. HE (Hotoe Engine), WA and EWA arrive on July 22, SWA on the 23rd. SWAs are system WAs, built on system frameworks and not meant to be cross-platform. All of it lives in `Philosophy.md`.
 
It's also then that the README's title spells out the name: Hotoe, Hide On Top Of Everything. The application lives on top of everything and takes no room away from windows.
 
On July 23 the philosophy reaches what is, for the time being, its final version. `DeveloperQA.md` appears next to it, because even the final version is highly ambiguous and may well leave the reader with questions.
 
### July 24–31
 
On July 24 `Fluent-X.md`, the API documentation, is written, and on the 25th Hotoe-Wayland is born with a first engine in Python. From then on the work is almost daily. Unlike Waydland, Hotoe was prototyped in Python from the start, so development moved very fast. By July 28 there's a file API, `exec()` and `openExternal()`, and on the 29th the `hhotkeys` hotkeys are added. By the end of the month the README has a quick start. On December 6 it will be simplified, and the emphasis on getting started quickly will stay with Hotoe from v0.1.0 to this day. Also on July 31 come the Manners: a list of rules for how an EWA should behave on the user's screen.
 
Windows has a story of its own. On July 24 a separate developer sets up their own repository, and on the 31st prototypes of a window with input regions appear there. They chose to write in C instead of moving to Python, even though Python was already among the dependencies. The Windows version is built on Win32 and was far harder to implement.
 
## August: The First Releases
 
### August 1–5
 
The engine gets a cleanup: call parsing is moved out of it, and `manifest.json` appears. Meanwhile the README and `Fluent-X.md` are rewritten again and again. The project now has to be explained to others, since someone else has already started building Hotoe-Windows.
 
### August 7–14: v0.1.0
 
The `hotoe` CLI appears on August 7. **v0.1.0** ships on the 12th, **Wayland v1.0.0** on the 14th. Linux is marked stable, Windows alpha, and macOS is only planned. By August 11 the old `PHILOSOPHY.md` has already been declared obsolete.
 
### August 15–19
 
The project gets a face: work on the logo on the 15th, more than twenty edits to the README on the 17th. On the 18th, Selor appears.
 
Selor becomes the first proof that Hotoe is an idea that works. Written back on 0.1.0, it still runs on 0.5.1.
 
On the 19th `EWAs.md` is started, with definitions of EWAs. It will never be finished. Trying to split the philosophy into separate files (the questions, the application model, the explanations of what Hotoe is) would only have gone on holding development back.
 
### August 20–29: v0.2.0
 
After five weeks without changes, Waydland is closed down: on August 20 it's marked abandoned. Most of its code was about visuals, but why write visuals in a language that wasn't made for frontend work? Take GTK: styles that half work, hardly any animation presets or libraries of ready-made components. The applet visuals were already being written in HTML, and icons were once again calling for a configuration language of their own. So the decision is made to close Waydland and concentrate on building the whole desktop in HTML. Early versions of the README, around this date, carry slogans saying backend languages have no business in frontend jobs like putting together your own desktop.
 
On August 22 comes **Hotoe-Wayland v1.1.0**, with most of the syntactic sugar replaced by plain JS.
 
**v0.2.0** follows on the 29th, along with the first `CHANGELOG.md`. In most cases old projects run unchanged.
 
Backward compatibility is guarded on purpose here: the whole release is about making development more convenient without losing old applications. By and large, no one will ever come across v0.1.0 again, and few people care, but still.
 
## September
 
Between August 29 and October 6 there are no commits in the Hotoe repositories. The project needed applications written on it for a gallery, a website of its own, and a strategy for getting the word out. All of that work happened away from GitHub and never reached the kind of conclusion that could be listed here as a result. Its traces will show in October's changes.
 
## October–November
 
The rework. All the future optimizations took shape here, and most of them still aren't implemented in 0.5.1. Old bugs, brought to light by the experience of writing applications, are fixed.
 
The details follow.
 
### October 6–18
 
Work resumes: the guide is rewritten, and connecting a third-party backend over ZeroMQ is fixed. `hhotkeys` is removed because of the difficulties on Wayland.
 
On October 8 Windows is marked "paused": for lack of suitable tasks, it's hard to explain to a maintainer what they would need to do.
 
One of the hardest stages begins: a homegrown cross-platform rasterizer for input regions. It's written in JS, so it won't have to be rewritten every time the backend changes.
 
### November 5–13
 
The CLI gains `hotoe update` and sheds its unimplemented commands. On November 8 `PHILOSOPHY.md` is deleted. Until then it had merely been marked as archived; now it has passed into history for good.
 
### November 24: v0.3.0
 
Out come **v0.3.0** and **Wayland v1.2.0**. The rasterizer is ready, and input regions are now set with the `sir` HTML attribute or by hand. According to the changelog, 0.3.0 is what the first version should have been.
 
The centerpiece of the release is that very rasterizer: it reproduces `clip-path`, rounded corners and rotations, and lays the groundwork for the move to Qt. The SIR parser also leaves the CLI along the way.
 
By bringing complex input regions, 0.3.0 took "don't think in rectangles" further, even as it was already drifting away from the old ideas.
 
The rasterizer may be done, but at the time of 0.3.0 Hotoe-Windows still hasn't released even a 0.1.0. The author of the Windows project, partly because of personal troubles, says Windows most likely won't make it into v1.0.0: the Wayland alphas change too often to keep up with.
 
## December
 
A new engine.
 
### December 5–6: v0.4.0
 
The biggest turning point since the project was born. The engine moves from GTK4 and WebKitGTK to Qt6 and Chromium, and in some environments it now uses around 300 MiB less memory. **v0.4.0** and **Wayland v2.0.0** are released, `hotoe list` and `hotoe close` appear, and the trouble with closing applications that lack CLOSE() is gone. The next day the quick start is simplified, and the manners are finally cut out. They should have left together with `Philosophy.md`; `EWAs.md` will be deleted on December 24.
 
### December 12–16: v0.5.0
 
With **v0.5.0** and **Wayland v2.1.0**, several applications can run in a single engine. No more cramming projects into big single-page files: they can be split into smaller ones without giving up performance. On December 15–16 the README and the installation guide are rewritten.
 
By now the elaborate terminology has fallen away. WA and SWA stayed behind in the deleted `PHILOSOPHY.md`, and in the December rewrite of the README, EWA leaves too. Instead of a new category of applications, the project is explained more simply: a quick way to build a DE with HTML, CSS and JS.
 
### December 24–25
 
The project moves to an organization. The documentation goes to the new `Hotoe/main`, while the CLI code stays, history and all, in `Hotoe/HotoeCLI`. At 00:44 on December 25, **v0.5.1** is released with updated links.
 
## Afterword
 
The next versions probably won't make it into this chronology, at least not right away. This file exists for the history that gets lost in deleted branches, and for the background work that never touched version control. As I see it, from now on all the remaining work will be documented by commits.
 
It was written now mostly because writing it later would have taken literal days of checking facts and verifying dates. This file covers the project from zero to almost six months of existence, and putting it together already took me more than 15 hours.
 

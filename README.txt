INTERIOR INSPECTOR - Windows version

Unzip the whole "Interior Inspector" folder anywhere, then double-click "Interior Inspector.exe".
Nothing to install on Windows 10 and 11. Works with any mod manager (MO2, Vortex, Wabbajack, Nolvus) and manual installs.

What is in the folder:
  Interior Inspector.exe             the window (a small program; the tool itself is the page below)
  page\interior-inspector.html       the tool. You can also open it in a browser: it is the same tool.
  Microsoft.Web.WebView2.*.dll,      Microsoft's files to show the page in the window
  WebView2Loader.dll

The program doesn't connect to the internet, doesn't need admin rights and installs nothing.
Its only saved data (settings, remembered folders, the patch basket) is in %LOCALAPPDATA%\InteriorInspector.
Delete that folder to reset it.

The first time, Windows may say "Windows protected your PC": the program is new and not signed.
Click "More info", then "Run anyway".

==============================================================================

Interior Inspector 1.0 for Skyrim SE / AE
==========================================

The interior companion of Terrain Inspector. It reads your plugins and checks
every interior (houses, inns, dungeons, caves...) that your mods change.

HOW TO USE
1. Open "interior-inspector.html" in Chrome or Edge (double-click it).
   It can live anywhere: no install, works offline, nothing is uploaded.
2. Pick how you install mods (MO2, Wabbajack, Nolvus, Vortex, manual) and
   pick your folder, exactly like in Terrain Inspector. If you used
   Terrain Inspector in the same browser, it may offer to reopen the same folders.
3. Press "Check interiors".

ONLY REAL PROBLEMS (default)
 - By default the list shows only what you would notice in game:
   crashes (deleted navmesh, deleted doors or objects something depends on,
   doors leading nowhere), NPCs who can't move or get stuck (no navmesh,
   followers that won't use a door, a big object that cuts a passage in two,
   broken navmesh joins), light flicker and missing objects.
 - Mods simply overriding each other (objects, navmesh, interior settings),
   small overlaps, and objects on the navmesh that NPCs can walk around are
   NOT shown: they're normal in a modlist. Every rule is measured on your
   own files (walkable area, door links, real shapes), never on mod names,
   so it works the same for any modlist.
 - "Show everything (for mod authors)" brings the full list back, with the
   navmesh "choose whose version to keep" fixes.

WHAT IT CHECKS
Navmesh (where NPCs and followers can walk)
 - navmeshes deleted by a mod (a known crash cause)
 - a navmesh changed by several mods: only the last one counts. Marked
   Serious when the losing mod's objects now stand on the navmesh in use
 - two navmeshes lying on the same floor
 - navmesh edges joined to something that no longer exists
 - load doors with no door triangle (followers won't follow you through)
 - navmesh leading to a deleted or missing door
 - interiors left with no navmesh at all
Walls, lights and objects
 - light and shadow flicker: the game draws only 4 shadow-casting lights at
   once (and, without Community Shaders' Light Limit Fix, about 7 lights
   on one surface). Where mods push a spot over that limit (the original
   game stays within it), the extra lights switch off and on as you move.
   The lights involved are listed with the mods that add them or make them
   cast shadows. Fix: untick the shadow flag on the extra lights (xEdit), or
   use the SKSE plugin Intellightent.
 - mesh files missing: objects that are invisible in game (needs your
   game's archives to be found)
Doors
 - doors leading nowhere, to a deleted door or into a deleted interior
 - door pairs that don't lead back to each other
 - arrival points far from the door on the other side
Objects
 - objects deleted instead of disabled (fix: xEdit "Undelete and Disable")
 - objects changed by several mods (only the last one wins)
 - objects placed where the navmesh still runs (NPCs walk into them)
 - two mods putting objects in the same spot
Interior settings
 - lighting, lighting template, image space, music, acoustics, water,
   owner, location, encounter zone, flags: changes one mod makes that a
   later mod overwrites

Before judging, the tool measures the original game's own interiors (how
often its doors are linked to navmesh, which objects it places over navmesh
on purpose, like rugs, arches and ladders) so it only flags what the game
itself doesn't do.

3D VIEW CONTROLS
 - The camera works like Terrain Inspector's: it turns around the point you
   are looking at. Drag to turn, right-drag or Shift + drag to slide,
   W A S D to move across the floor.
 - Wheel: zoom toward whatever is under the mouse (wall, object, floor), as
   close as you like.
 - Freecam: the camera button at the bottom right (or F) lets you fly
   through the interior. Drag to look around, W A S D to fly where you
   look, Space / Q up and down, Shift faster, wheel forward or back. Speed
   has its own slider (or Page Up / Page Down), so the wheel never changes
   it. Press the camera button again to go back to the orbit camera. The
   tool remembers which one you used last.
 - C or the target button: back above the whole interior. Opening another
   interior or clicking a finding places you in front of it.
 - H or the eye button hides everything over the picture (panels, markers,
   navmesh, boxes); the full-screen button fills the screen with the 3D.
 - ? opens the tutorial again (it shows by itself the first time).

HOW IT LOOKS (3D "Look" menu)
 - Clear (for checking): flat, even light, best to spot problems.
 - Vanilla, Lux and Community Shaders are three different ways of lighting,
   after how each one really lights an interior in game (not just brighter
   or darker versions of each other). Normal maps add surface detail and
   textures near the camera load sharp (up to 2048) once the camera rests.
   * Vanilla: the original game's own lighting settings and bulbs, with
     every mod's lighting changes left out (Lux or not). The engine as
     shipped: at most 4 lights on an object, no shadows, a strong flat
     ambient light from the lighting template, the template's fog (the
     blue-grey haze of caves), plain shine, a gentle tone curve. No light
     rays or beams: the game has none.
   * Lux: Lux's own lighting templates and bulbs (from your load order),
     made for ENB, plus the light candles, fires, braziers and lanterns give
     off by themselves with ENB Light / particle lights. Almost no "fake" ambient light: light comes from the
     sources (fires, candles, windows), ceilings and corners stay dark, no
     interior fog (Lux removes it), every light counts (ENB Light), Lux's
     window light beams, filmic contrast with warm light and cool shadows,
     bloom around bright spots, vignette.
   * Community Shaders: your load order's lighting (plus particle lights
     from flames, as with Light Placer), rendered the CS way: no
     light limit (Light Limit Fix), inverse-square falloff (hot near the
     source, a long soft fade), light bounced off nearby surfaces filling
     the corners (screen-space GI), sunlight through windows made stronger
     (Interior Sun), glossy physically based highlights, lighter fog, a
     neutral natural grade.
 - It starts on what your setup uses (Community Shaders if found, else Lux
   if installed, else Vanilla); the tool remembers your choice.
 - It's an approximation: light is computed per vertex, no real-time
   shadows, ambient occlusion or depth of field.

COMPARE TWO VERSIONS OF AN INTERIOR (3D, "⇆ Compare")
 - Splits the 3D picture with a line: one version of the interior on the
   left, another on the right. It opens with the original game on the left
   and your load order on the right, both in the Look you use (Vanilla, Lux
   or Community Shaders). Each side uses its own lighting settings and
   bulbs (the original game's for "Original game", only the mods in it for
   "Only <mod>") and its own exposure, so both are seen as that setup
   really looks with your Look. Drag the round handle to slide between them;
   the camera moves both sides together.
 - Each side can be: your load order, the original game, "Only <mod>" (that
   mod as its author made it: the mod plus the plugins it is built on) or
   "Without <mod>" (your setup minus that mod and the patches built on it).
   Example: Only JK's Understone Keep | Only A Hole in the Wall.
 - Works in every Look (Vanilla / Lux / Community Shaders): each side is lit
   by its own bulbs. Objects can be clicked on the left side; the navmesh
   and the findings are drawn on your load order's side.

PLAYER HOMES ("Homes" tab)
 - Every player home in your setup, with what it really has in your load
   order: beds, child beds, forge, anvil, workbench, grindstone, tanning
   rack, smelter, alchemy, enchanter, cooking, shrine, mannequins, weapon
   racks, display cases, bookshelves, planters, storage (with counts).
 - Click the features you want: only the homes that have all of them stay.
   Click a home to walk through it in 3D. Hearthfire homes are counted as
   fully built.

NPC WALK TEST (3D, "🚶 Walk test")
 - Click where an NPC starts and where it should go, on the floor. The tool
   plans the route on the navmesh the way an NPC does and draws it:
   * yellow line: the route NPCs take;
   * no route: the walkable area is cut; a yellow cross shows how close NPCs
     get, and which plugins' navmesh is around that spot.
 - This module is optional and can be removed without touching the rest.

FINDING INTERIORS
 - The Interiors list (and the problems list) can be filtered by region
   (the hold: The Rift, The Reach...) and by kind of place (dungeon, inn,
   house, temple, player home...), read from the game's location records.
   Each interior shows its region, place and kind. The search also matches
   the place and region names.

WALL AND FLOOR TEXTURES (makes a patch)
 - Click any wall or object (2D plan or 3D): the pop-up shows its model, each
   texture it uses, and every mod that has its own copy of that texture.
   (star) = the copy the game uses today. Click another mod's copy to preview
   it in 3D at once; "Other texture..." lets you pick any texture instead.
   A choice applies to every piece with that texture in this interior.
 - Why one wall differs from the next: a mod that ships its own MODELS
   (e.g. an interiors overhaul) can point them to its own textures, while
   pieces whose model comes from another mod (lighting mods, fixes) keep the
   old textures. The pop-up shows the model's versions too; switch it there.
 - ALL IN ONE: open an interior and press "One texture mod for this whole
   interior", pick the mod (e.g. Extravagant Interiors) and Apply. It also
   lists what that mod has nothing for. Details:
 - One look per interior: in the side panel, "Wall & floor textures" shows
   which mods the textures here come from now (e.g. two overhauls mixed), and
   lets you pick ONE main mod for the whole interior: its models AND its
   textures are used on every piece there. Where it has no version of a
   model, the version whose textures it covers best is used; where it has no
   version of a texture, use the original game's or keep what wins now.
   "Restyle the pieces it has no version of" (on by default) handles pieces
   another mod ADDED with its own model, e.g. Lux's own window pieces
   (Lux_SMdCWinSol03...): the main mod can't have a version of those, so
   their textures are swapped for the ones the main mod uses on the same
   parts of its own models.
 - "Same piece, two looks" marks a retexture that only reached some pieces.
 - Your choices are kept for the patch (see PATCHES below).

DISABLING OBJECTS (makes a patch, like Terrain Inspector)
 - Click any object in 3D. In its pop-up:
   * "Preview without it" hides it in 3D so you can see the room without it.
   * "Disable it (patch)" adds it to the basket. "Undo" takes it back out.
 - It is switched off the way you would do it by hand in xEdit: the object is
   copied into Interior Inspector - Fixes.esp, marked "initially disabled",
   and its enable parent is set to the player with "opposite of parent".
   Nothing is deleted, so it is safe for saves and for other mods that point
   to that object. Remove the patch and it comes back.

NAVMESH AND WALL FIXES (makes a patch)
 - Every fix has a Preview button: the fix is shown in 3D and on the plan
   before you keep it (a wall piece appears; a navmesh is swapped).
   "Keep for the patch" only adds it to the basket; nothing is written
   until "Download all patches".
 - On some navmesh findings (open the interior, click the finding) there is
   a Fix box:
   * "Navmesh changed by several mods": choose whose version to keep. A star
     marks the suggested one (the mod whose objects stand where the navmesh
     in use runs).
   * "Navmesh deleted", two ways:
     - Keep the place as the mod made it (a pond, a new room) without the
       crash risk: the navmesh comes back but is moved far below the
       interior, like xEdit's "Undelete" does it. NPCs keep walking where
       the mod's own navmesh lets them. Suggested when another navmesh now
       covers that floor.
     - Bring back the version from before it was deleted (NPCs can walk
       that floor again).
     If a new navmesh now covers the same floor it says so: then it's
     usually better to leave it.
   * "All navmesh removed": bring the original navmesh back.
 - "Object blocks a passage" is checked with the object's real shape: it
   has to fill the space between the floor and head height and cut the
   walkable floor in two. A rock hanging overhead doesn't count.
 - "Deleted objects (can crash)" is only shown when something provably
   still points to the deleted object: the door on the other side still
   leads to a deleted door, or objects still use it as their enable parent.
 - Objects hidden "under the world" only count as removed if they went far
   below where they were: deep interiors like Kagrenzel are just deep.

PATCHES: ONE BUTTON FOR EVERYTHING
 - Every fix (textures and navmesh, in any number of interiors) is kept in
   the "Patches" basket at the top right. It is saved in your browser, so
   closing the page or the PC doesn't lose it: next time you load the same
   modlist the fixes come back. Closing with fixes not downloaded yet asks
   first.
 - "Download all patches" makes ONE zip, installed as ONE mod:
     Interior Inspector - Textures.esp   (+ the texture/model files it uses)
     Interior Inspector - Fixes.esp      (navmesh fixes + wall pieces put back)
     Interior Inspector - what this patch does.txt
   MO2: Install a new mod from an archive, pick the zip, enable it, and put
   the plugins at the very end of the load order.
 - Both plugins are flagged ESL (light): they use no plugin slot. They are
   .esp files with the ESL flag on purpose: a file named .esl is always
   loaded before every .esp, so it could not override Lux, JK's and the
   others. A flagged .esp loads where you put it (last) and is still light.
 - Changed your mind or added more? Press Download again and install the new
   zip over the old one (replace). Re-make it after updating those mods.

WHAT YOU SEE
 - Problems: everything found, red / orange / yellow, filter by type,
   plugin or text.
   "🛠 Fix all" puts the recommended (★) fix of every navmesh problem in the
   patch basket in one click; press "✕ Untick all" to take them back out.
   Problems that need your judgment are left for you to choose.
 - Interiors: every interior your mods touch, which mods touch it, and its
   findings. Search by name or editor ID.
 - Plugins: each plugin, how many interiors it changes, its findings.
 - Click an interior: a plan seen from above with the navmesh (blue),
   every object coloured by the mod that placed or moved it, deleted
   objects, load doors and where they lead, and each finding on the map.
   Levels for interiors with several floors. Click any object to see its
   full history (which plugin placed it, who moved it, who deleted it).
 - 3D view: the interior with its real meshes and textures (when your
   archives / mod folders were picked), the navmesh on top, a ceiling cut
   to look inside from above, and "Colour by plugin".

 - A piece drawn plain (no texture)? Click it in 3D: under each texture the
   panel says why, e.g. the file isn't in anything you gave the tool (pick
   the whole modlist or Data folder, not just one mod), or it's saved as
   BC7 and your browser can't draw that (Chrome or Edge on Windows can).
 - "coc" console command for each interior, and a CSV export.

HONEST LIMITS
It reads plugin records only: no scripts, no collision inside meshes. Object
footprints come from each object's bounds, so "objects on the navmesh" and
"objects inside each other" are candidates to look at, not verdicts. A patch
made with both mods installed is recognised and lowered to "Check".

Hey ! If you find this mod useful or enjoy it, don't forget to endorse or
check out my other mods <3

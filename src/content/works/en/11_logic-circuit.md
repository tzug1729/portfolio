---
title: Developing a Half-Adder Using a Custom Lua Mod in Luanti
slug: logic-circuit
period: "2026/11 – 2026/11"
role: solo
tech: ["Docker", "Lua", "Luanti", "Mod", "Piskel"]
links:
  github: "https://github.com/tzug1729/logic_circuit"
  article: "https://qiita.com/tzug1729/items/fb3bed59eb68acec1afa"
order: 10
---

## Why I built it

This project started in a server infrastructure course where we used Luanti. The Minetest Game environment we used did not include Minecraft-style redstone functionality by default, so I decided to build my own circuit components.

I had been building redstone circuits in Minecraft for about six years. I wanted to apply that experience to implementing the components themselves, rather than only building circuits with existing ones.

## What I did

I set up a Luanti test environment on my Raspberry Pi using Docker Compose and developed a Lua mod that adds levers, wires, torches, and lamps.

I drew the lamp and torch textures as 16×16-pixel sprites in Piskel. I defined the lever and wire geometry using coordinates in Lua and made the wires change shape according to neighboring connections. The lamps display 0 when unpowered and 1 when powered, making the circuit state easy to inspect.

After checking that I could build OR and AND circuits, I drew on my six years of Minecraft circuit-building experience to construct a half-adder that adds two 1-bit inputs. Instead of using a dedicated XOR component, I combined AND, OR, and torch-based NOT operations. I checked all four input combinations and confirmed that the sum and carry outputs were correct.

I wrote the initial lamp and lever code and created the textures myself. I then used AI assistance for signal processing, automated tests, and release preparation. I published the mod on GitHub, with the code under the MIT License and my original textures under CC BY 4.0. I am documenting the installation process and circuit construction in a Qiita article.

## Where I got stuck

Creating the appearance of a component and making it behave correctly as part of a circuit presented different challenges. My early lamps could also be toggled manually, which sometimes left their state inconsistent with the lever. I revised the design so that the lamp state was determined by its input signal.

Torch behavior also required more precise rules than simply switching off when a nearby wire was powered. A torch needed to invert the power state of the block it was attached to. Defining this behavior, along with power transmission through blocks and directional wire connections, meant turning rules I had used intuitively in Minecraft into explicit specifications.

I originally planned to build a 2-bit adder, but narrowed the scope to a half-adder after considering the work required to implement and test the components. This allowed me to arrange the inputs and outputs so they could be inspected together and record all four input combinations in screenshots.

## What I learned

I learned the basic structure of a Lua mod and how to create in-game components using textures and coordinate-based geometry. I also learned how important it is for visible connections to match the actual signal paths.

This project gave me a way to translate six years of Minecraft circuit-building experience into explicit rules for power transmission and inversion. Implementing familiar behavior helped me discover details that I had previously understood only intuitively.

Preparing the mod for distribution also taught me that working code is only part of a release. Clear installation instructions, recorded test results, and appropriate licenses for both code and artwork are necessary for other people to use the project.
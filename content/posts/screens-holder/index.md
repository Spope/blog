+++
date = '2026-12-16T10:56:21+01:00'
draft = false
title = 'Screen Holder'
description = 'Look Ma, no hands'
tags = ['3D print', 'AI']
featured_image = 'pics/render.png'
featured_image_class = 'cover bg-center'
+++

# Introduction

When I'm sitting at my desk, I usually put my iPad under my screen on a plywood base I made, and my phone on one side of the desk, except when I need to charge it, in which case I use a dock. I've always thought that my desk would look cleaner with both the iPad and the phone hanging under the screen.
![My desk before](pics/before.jpg)
Anticipating this, I had already bought a MagSafe phone case. As for the iPad, I like it without a case, and fortunately, Apple has put magnets in the back that we can use to hold it. I found this 3D print on [MakerWorld](https://makerworld.com/en/models/3287446-ipad-air-pro-11-magnetic-wireless-vesa-wall-mount?from=search#profileId-3729477) that uses those magnets to hold an iPad, while being really low-profile and almost invisible. My idea was to 3D print an arm, screwed into the VESA mount of my screen. So the plan was ready, but I never took the time to start designing it, as the amount of work seemed quite high for the benefit I would get from it.

So it stayed like that for a few weeks, until I heard about [SolidCraft](https://solidcraft.io/). It's related to the [Artcraft project](https://getartcraft.com/). Basically, it's a rewrite of Fusion: free, open source and with an MCP server. It was this last point that I wanted to test. Was it possible to get this nice arm for my devices without spending the many hours needed to design and tweak it?

# How I tested it

I installed both the app and its MCP server, drew a quick sketch of a cross section of my screen, and asked Claude to start working on it. I added some details to this prompt, like the fact that I would be 3D printing it, the size of my printer and the sizes of my devices (it got their weights online). And to test it, I asked it to make the arm kind of retractable, so that I could hide it when the devices are not on it, and to let me adjust the position of both devices to the left.

![The cross-section sketch of my screen. As you can see, it's minimalist](pics/sketch.png)

On the first try, it gave me a really nice arm, well designed, with its 3MF file ready to print. There was only one "error"; otherwise, it could have been printed as is. The error was in the cable management: it routed the cables through holes that could not accommodate the USB-C plug. This is the only real fix I asked for; my other prompts were more fine-tuning than fixes. I'd say it took me 7 or 8 iterations before asking for a document with exploded views, cross sections and a BOM for the hardware needed.

{{< gallery >}}
{{< thumb src="pics/explodedView.png" alt="Exploded view of the arm" >}}
{{< thumb src="pics/renders.png" alt="Some renders from different angles" >}}
{{< /gallery >}}

# Printing and assembly

{{< gallery >}}
{{< thumb src="pics/pieces.jpg" alt="Printed parts and hardware" >}}
{{< thumb src="pics/front.jpg" alt="Assembly done" >}}
{{< thumb src="pics/back.jpg" alt="Viewed from the back" >}}
{{< thumb src="pics/installation.jpg" alt="The installation was quite easy. Yes, I should do something about this DisplayLink dock" >}}
{{< /gallery >}}

# The result

The result is great. I think I will increase the angle of the support: right now it's too vertical, which makes reading less comfortable. It's only a prompt away... I just need to order a Smart Connector charger for the iPad and it will be done.

{{< gallery >}}
{{< thumb src="pics/frontFinished.jpg" alt="With the iPad" >}}
{{< thumb src="pics/side.jpg" alt="" >}}
{{< thumb src="pics/empty.jpg" alt="When empty" >}}
{{< thumb src="pics/empty2.jpg" alt="When empty" >}}
{{< thumb src="pics/up.jpg" alt="Hidden" >}}
{{< /gallery >}}

# How I feel about this project

As is often the case with AI, the results are impressive. This project is not really complex, but there were many opportunities to make mistakes, and it created a great solution. I guess that if my prompt had been a little bit more precise, the cable routing would have been perfect on the first try.

Now, was this project enjoyable? Yes, seeing a real solution to my problem pulled out of a hat like that is exhilarating. But the sense of achievement is not the same as with an "organic" project. Some projects with complex problems take some time, and I like having those puzzles to solve, thinking about them, sketching something and landing on a satisfying solution.

But there are a lot of ideas that we like, just not enough to spend the time they require. In those cases, AI is a great solution. From there, everyone will have their own point of view: running X projects in parallel so as not to be left behind, or avoiding it completely, head in the sand like an ostrich.

And right when I finished this, Anthropic announced [3D Builds](https://claude.com/resources/articles/claude-3d-builds), this exact solution, but fully integrated into the Claude ecosystem. And again, it's both exciting, and inevitable.

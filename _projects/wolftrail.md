---
layout: post
title: "Wolf Trail to Jutland"
image: "/assets/projects/wolftrail-thumbnail.png"
image_alt: "Map of the wolf's route from north-east Poland through Germany to Jutland"
excerpt: "An interactive map of how wolves spread from Poland to Denmark."
date: 2026-12-06
lang: en
ai: true
---

<iframe id="wolf-trail-frame" src="/assets/projects/wolf-trail-v2.html" title="Wolf Trail to Jutland, interactive map" style="width:100%; height:1400px; border:1px solid rgba(56,189,248,0.12); border-radius:10px; display:block;"></iframe>
<p style="font-size:0.85em; text-align:right;"><a href="/assets/projects/wolf-trail-v2.html" target="_blank">Open full screen ↗</a></p>
<script>
  (function () {
    var f = document.getElementById('wolf-trail-frame');
    function fit() {
      try {
        var b = f.contentDocument && f.contentDocument.body;
        if (b) f.style.height = Math.ceil(b.getBoundingClientRect().height) + 2 + 'px';
      } catch (e) {}
    }
    f.addEventListener('load', function () {
      fit();
      try { new ResizeObserver(fit).observe(f.contentDocument.body); } catch (e) {}
    });
  })();
</script>


Animals around the world are adapting to changing environments. For some, that means moving into new and better habitats.

In 2012, a wolf was seen in Denmark for the first time in almost 200 years.

Today, Denmark has at least 49 adult wolves.

So how did the wolves get here, and why Denmark?

There is broad agreement that they came from north-east Poland, through Germany, and on to Jutland.

Why they came is less clear. Rising temperatures have been suggested, but so have legal protection and plenty of prey, such as red deer.

To explore these patterns visually, I used Claude to build an interactive map. It follows the wolves' journey alongside red deer numbers and temperature in Poland, Germany and Denmark.

Drag the slider from 1995 to today, and a wolf marker follows the front of the spreading population, from Poland to Jutland. Note that there are some gaps in the data. Route dates before 2000 are inferred. Denmark has no wolf counts for 2018–2020, Poland has no data after 2022, and the temperature series ends in 2020.

Above each country, small arrows show whether wolves, red deer and temperature rose or fell that year.

Below the map, charts show how each of them changed over time.

The wolf marker is not one animal, but marks the front of the spreading population (i.e. first year a wolf is documented).

Between these points, it moves at a steady pace. In reality, wolves spread in jumps, and single wolves can run far ahead, like the one that reached Thy in 2012.

When turning on uncertainty, a blur shows how far ahead or behind the front could have been, based on how precisely each arrival is dated.

From the map, it appears that wolves multiplied many times over, while red deer and temperature changed far less.

**Disclaimer:** Sources were found and read by an AI (Claude) and subsequently validated by me. Still, I would discourage using this tool as a primary source of evidence, and all numbers should at least be carefully reviewed and validated by the user before use.
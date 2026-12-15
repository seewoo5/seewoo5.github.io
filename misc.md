---
layout: single
title: Miscellaneous
permalink: /misc/
---

![image](../assets/setup.png)

I'm a dj, and I mostly play techno / trance / house. Check out my [Soundcloud](https://soundcloud.com/aftrmath-dj) and [YouTube](https://www.youtube.com/channel/UCv2LsKzh8sdzXeMWa99dn_A).


Booking: [instagram](https://www.instagram.com/aftrmathdj/) / [email](mailto:djaftrmath@gmail.com)

<iframe width="100%" height="300" scrolling="no" frameborder="no" allow="autoplay" src="https://w.soundcloud.com/player/?url=https%3A//api.soundcloud.com/playlists/1267871122&color=%23ff5500&auto_play=false&hide_related=false&show_comments=true&show_user=true&show_reposts=false&show_teaser=true&visual=true"></iframe><div style="font-size: 10px; color: #cccccc;line-break: anywhere;word-break: normal;overflow: hidden;white-space: nowrap;text-overflow: ellipsis; font-family: Interstate,Lucida Grande,Lucida Sans Unicode,Lucida Sans,Garuda,Verdana,Tahoma,sans-serif;font-weight: 100;"><a href="https://soundcloud.com/aftrmath-dj" title="aftrmath" target="_blank" style="color: #cccccc; text-decoration: none;">aftrmath</a> · <a href="https://soundcloud.com/aftrmath-dj/sets/techno-mix" title="Techno mix" target="_blank" style="color: #cccccc; text-decoration: none;">Techno mix</a></div>

<iframe width="100%" height="300" scrolling="no" frameborder="no" allow="autoplay" src="https://w.soundcloud.com/player/?url=https%3A//api.soundcloud.com/playlists/soundcloud%253Aplaylists%253A1756932036&color=%23ff5500&auto_play=false&hide_related=false&show_comments=true&show_user=true&show_reposts=false&show_teaser=true&visual=true"></iframe><div style="font-size: 10px; color: #cccccc;line-break: anywhere;word-break: normal;overflow: hidden;white-space: nowrap;text-overflow: ellipsis; font-family: Interstate,Lucida Grande,Lucida Sans Unicode,Lucida Sans,Garuda,Verdana,Tahoma,sans-serif;font-weight: 100;"><a href="https://soundcloud.com/aftrmath-dj" title="aftrmath" target="_blank" style="color: #cccccc; text-decoration: none;">aftrmath</a> · <a href="https://soundcloud.com/aftrmath-dj/sets/mixes-from-random-places" title="Mixes from random places" target="_blank" style="color: #cccccc; text-decoration: none;">Mixes from random places</a></div>

<iframe width="996" height="560" src="https://www.youtube.com/embed/i1bM0CQxh88" title="[Video] TECHNO-LOGIC MIX XXI" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" referrerpolicy="strict-origin-when-cross-origin" allowfullscreen></iframe>

<p></p>

<details>
<summary>Upcoming events:</summary>

<iframe src="https://ra.co/widget/eventlisting?dj=aftrmath" height="250" width="640" frameborder="0"></iframe>


</details>

<details>
<summary>Past events:</summary>

<p align="center">
<img src="/assets/images/KLUBNACHT240914.jpeg">
</p>

<p align="center">
<img src="/assets/images/KLUBNACHT240511.jpeg">
</p>

<p align="center">
<img src="/assets/images/SPACEDREAM240229.png">
</p>

<p align="center">
<img src="/assets/images/TUNNEL231117.jpg">
</p>

<p align="center">
<img src="/assets/images/SUPERB230421.jpeg">
</p>

</details>
---

<a href="https://stackexchange.com/users/8720939"><img src="https://stackexchange.com/users/flair/8720939.png" width="208" height="58" alt="profile for Seewoo Lee on Stack Exchange, a network of free, community-driven Q&amp;A sites" title="profile for Seewoo Lee on Stack Exchange, a network of free, community-driven Q&amp;A sites" style="margin-right:0.8em"></a>
My StackExchange profile.

---

<link rel="stylesheet" href="https://cdn.jsdelivr.net/npm/@cubing/icons@3.1.0/dist/lib/@cubing/icons/cubing-icons.css">
<style>
#wca-card { display: none; vertical-align: middle; margin-right: 1.15em; align-items: center; gap: 0.8em; max-width: 100%; box-sizing: border-box; padding: 0.5em 0.8em; border: 1px solid rgba(128, 128, 128, 0.5); border-radius: 4px; color: inherit; text-decoration: none; font-size: 0.7em; line-height: 1.4; }
#wca-card img { width: 64px; height: 64px; object-fit: cover; border-radius: 4px; }
#wca-card .wca-row { display: block; font-variant-numeric: tabular-nums; }
#wca-card .cubing-icon { margin-right: 0.5em; font-size: 1.2em; line-height: 1; vertical-align: middle; }
</style>
<p><a id="wca-card" href="https://www.worldcubeassociation.org/persons/2018LEES06"></a>
<span id="wca-link"><a href="https://www.worldcubeassociation.org/persons/2018LEES06">My WCA profile</a>.</span></p>
<script>
(function () {
  // All current WCA events, in WCA order. Events without a record are skipped.
  var events = [
    ["333", "3x3"], ["222", "2x2"], ["444", "4x4"], ["555", "5x5"], ["666", "6x6"], ["777", "7x7"],
    ["333bf", "3x3 blindfolded"], ["333fm", "3x3 fewest moves"], ["333oh", "3x3 one-handed"],
    ["clock", "Clock"], ["minx", "Megaminx"], ["pyram", "Pyraminx"], ["skewb", "Skewb"], ["sq1", "Square-1"],
    ["444bf", "4x4 blindfolded"], ["555bf", "5x5 blindfolded"], ["333mbf", "3x3 multi-blind"]
  ];

  // Most results are times in centiseconds.
  function time(value) {
    var minutes = Math.floor(value / 6000);
    var seconds = ((value % 6000) / 100).toFixed(2);
    return minutes ? minutes + ":" + seconds.padStart(5, "0") : seconds;
  }

  // Multi-blind is encoded as DDTTTTTMM: 99 - (solved - missed), seconds, missed.
  function multiBlind(value) {
    var missed = value % 100;
    var seconds = Math.floor(value / 100) % 100000;
    var solved = 99 - Math.floor(value / 10000000) + missed;
    return solved + "/" + (solved + missed) + " in " + Math.floor(seconds / 60) + ":" + String(seconds % 60).padStart(2, "0");
  }

  function format(eventId, type, value) {
    if (eventId === "333mbf") return multiBlind(value);
    // Fewest moves: singles are move counts, averages are move counts times 100.
    if (eventId === "333fm") return type === "single" ? value + " moves" : (value / 100).toFixed(2);
    return time(value);
  }

  fetch("https://www.worldcubeassociation.org/api/v0/persons/2018LEES06")
    .then(function (response) {
      if (!response.ok) throw new Error("WCA API: " + response.status);
      return response.json();
    })
    .then(function (data) {
      var card = document.getElementById("wca-card");
      var avatar = document.createElement("img");
      avatar.src = data.person.avatar.thumb_url;
      avatar.alt = "";
      var text = document.createElement("span");

      function row(content, bold) {
        var line = document.createElement(bold ? "strong" : "span");
        line.className = "wca-row";
        line.textContent = content;
        text.appendChild(line);
        return line;
      }

      row(data.person.name + " (WCA " + data.person.wca_id + ")", true);
      events.forEach(function (event) {
        var record = data.personal_records[event[0]];
        if (!record) return;
        var icon = document.createElement("span");
        icon.className = "cubing-icon event-" + event[0];
        icon.title = event[1];
        icon.setAttribute("role", "img");
        icon.setAttribute("aria-label", event[1]);
        var results = ["single", "average"].filter(function (type) {
          return record[type];
        }).map(function (type) {
          return format(event[0], type, record[type].best) + " " + type;
        });
        row(results.join(" / ")).prepend(icon);
      });

      card.append(avatar, text);
      card.style.display = "inline-flex";
      document.getElementById("wca-link").textContent = "My WCA profile."; // The card is the link now.
    })
    .catch(function () {}); // Keep the plain link if the API is unavailable.
})();
</script>

---
layout: page
title: Publications
subtitle:
show_sidebar: false
---

<div class="buttons has-addons" id="publication-switcher">
  <a class="button" href="#papers" data-target="papers">Papers</a>
  <a class="button" href="#artifacts" data-target="artifacts">Artifacts</a>
  <a class="button" href="#talks" data-target="talks">Talks</a>
</div>

<div class="publication-section" id="pub-papers">
{% bibliography --file papers --template scholartemplate --group_by year --group_order descending %}
</div>

<div class="publication-section" id="pub-artifacts">
{% bibliography --file artifacts --template scholartemplate --group_by year --group_order descending %}
</div>

<div class="publication-section" id="pub-talks">
{% bibliography --file talks --template scholartemplate --group_by year --group_order descending %}
</div>

<script>
  (function () {
    var sections = document.querySelectorAll('.publication-section');
    var buttons = document.querySelectorAll('#publication-switcher .button');

    function show(id) {
      if (!document.getElementById("pub-" + id)) {
        id = 'papers';
      }
      sections.forEach(function (s) { s.hidden = s.id !== "pub-" + id; });
      buttons.forEach(function (b) {
        var active = b.dataset.target === id;
        b.classList.toggle('is-primary', active);
        b.setAttribute('aria-current', active ? 'true' : 'false');
      });
    }

    buttons.forEach(function (b) {
      b.addEventListener('click', function (e) {
        e.preventDefault();
        history.replaceState(null, '', '#' + b.dataset.target);
        show(b.dataset.target);
      });
    });
    window.addEventListener('hashchange', function () { show(location.hash.slice(1)); });
    show(location.hash.slice(1));
  })();
</script>

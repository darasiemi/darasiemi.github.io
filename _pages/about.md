---
layout: about
title: about
permalink: /

profile:
  align: right
  image: dara.png
  image_circular: false
  more_info: >
    <p>School of Computer Science</p>
    <p>University College Dublin</p>
    <p>Dublin, Ireland</p>

news: true
selected_papers: true
selected_posts: true
social: true
images:
  slider: true
gsap: true
---

<section class="about-aspect about-aspect--research page-section" id="research" aria-labelledby="research-heading">
  <div class="page-container about-aspect-layout">
    <div class="about-aspect-label"><span>01</span> PhD research</div>
    <div class="about-aspect-content">
      <h2 id="research-heading">Understanding mental health through financial behaviour</h2>
      <p>
        I am a Ph.D. candidate in UCD's School of Computer Science, working with <a href="https://www.ml-labs.ie/">ML-Labs</a> and the
        <a href="https://moodmoney.ucd.ie/">Mood and Money Lab</a> under the supervision of
        <a href="https://people.ucd.ie/mark.matthews">Associate Professor Mark Matthews</a>.
      </p>
      <p>
        My research focuses on assessing mental health in people with bipolar disorder through financial data, statistical analysis,
        privacy-preserving machine learning, and participatory studies. It also spans data collection and engineering, machine learning modelling,
        and human-computer interaction.
      </p>

      <div class="about-aspect-education">
        <h3>Education</h3>
        <ul>
          <li>Ph.D. in Machine Learning (2027), University College Dublin</li>
          <li>Master of Science in Engineering Artificial Intelligence (2023), Carnegie Mellon University</li>
          <li>Bachelor of Science in Electrical &amp; Electronic Engineering (2019), University of Ibadan, Nigeria</li>
        </ul>
      </div>

      {% if page.selected_papers %}
        <div class="about-aspect-publications">
          <h3>Selected publications</h3>
          {% include selected_papers.liquid %}
          <a class="about-aspect-link" href="{{ '/publications/' | relative_url }}">Browse all publications &rarr;</a>
        </div>
      {% endif %}
    </div>

  </div>
</section>

<section class="about-aspect about-aspect--engineering page-section" id="engineering" aria-labelledby="engineering-heading">
  <div class="page-container about-aspect-layout">
    <div class="about-aspect-label"><span>02</span> Engineer</div>
    <div class="about-aspect-content">
      <h2 id="engineering-heading">Building LLM and ML systems from data to deployment</h2>
      <p>
        I am always working on something, following my curiosity and interests wherever they lead. I love learning, both for the joy of it and because it expands my capacity to solve more problems. I move with the confidence that comes from what I have learned and the humility to know there is always more to discover. Andrew Carnegie's words, <a href="https://www.cmu.edu/news/stories/archives/2021/august/orientation-convocation.html">“My heart is in the work”</a>, capture that spirit.
      </p>
      <p>
        My portfolio spans professional work, hobby projects, and hackathons. A few examples: at the <a href="{{ '/projects/5_project/' | relative_url }}">Huawei Tech Arena Ireland 2025</a>, my team won first prize for an LLM serving system optimized for both latency and accuracy, pairing deployment techniques such as batching, quantization, speculative decoding, and paged attention with careful prompting and decoding. <a href="{{ '/projects/4_project/' | relative_url }}">Financial Analysis AI</a> brings together LLMs, retrieval-augmented generation, and an AI agent to make Nigerian companies' annual reports easier to explore. And my <a href="{{ '/projects/1_project/' | relative_url }}">mental health MLOps project</a> takes multimodal stress prediction through the full ML lifecycle, from infrastructure and experimentation to deployment and monitoring.
      </p>
      <p>
        Across these and other projects, I draw on more than five years of data science and machine learning experience, alongside AWS and Azure certifications.
      </p>
      <div class="about-aspect-actions">
        <a class="about-aspect-link" href="{{ '/projects/' | relative_url }}">See my projects &rarr;</a>
        <a class="about-aspect-link" href="{{ '/cv/' | relative_url }}">View my CV &rarr;</a>
      </div>
    </div>
  </div>
</section>

<section class="about-aspect about-aspect--community page-section" id="community" aria-labelledby="community-heading">
  <div class="page-container about-aspect-layout">
    <div class="about-aspect-label"><span>03</span> Community</div>
    <div class="about-aspect-content">
      <h2 id="community-heading">Purpose can be a form of care</h2>
      <p>
        I co-founded RISE Initiative in my hometown of Oyo to help young people find purpose through leadership, career guidance, and the Sustainable Development Goals (SDGs).
        That commitment has taken me into community spaces in Nigeria, where I supported STEM education and opened conversations about mental and
        sexual health. While studying at CMU-Africa in Kigali, Rwanda, I led an online Python programme for African university students and a
        mindfulness session for secondary school students.
      </p>
      <p>
        With the Mentally Aware Nigeria Initiative (MANI), I led conversation cafés and mental health walks. With Aware Ireland, I now facilitate peer
        support for people living with depression, bipolar disorder, and related conditions. Across these paths, I want people to feel heard,
        supported, and able to shape their own wellbeing and futures.
      </p>
      <a class="about-aspect-link" href="{{ '/outreaches/' | relative_url }}">Explore my community work &rarr;</a>
    </div>
  </div>
</section>

{% assign carousel_images = "about_x1.jpeg,expert-generalist-institute-dinner.jpeg,dara5.jpeg,about_9.jpeg,aware_volunteering.JPG,about_105.jpeg,miua_volunteer.jpeg,about_7.jpeg,about_8.jpeg,about_1.jpeg,about_14.jpeg,about_4.jpeg,about_10.jpeg,about_2.jpeg,about_6.jpeg,about_11.jpeg,about_104.jpg,about_103.jpg,about_102.jpg,about_101.jpg" | split: "," %}

{% assign carousel_captions = "Computational Methods for Mental Health and Wellbeing Workshop Presentation at CIBB, Rome, Italy (2026)|At the Expert Generalist Institute's inaugural dinner at Dogpatch Labs, Dublin (2026)|Participating in the Tech Ireland Hackathon (2026)|ML-Labs Summer School (2026)|Aware Ireland Volunteer Training Weekend (2026)|At the Colosseum, Rome, Italy (2026)|Volunteering at the Conference on Medical Image Understanding and Analysis (2026)|Huawei Tech Arena Ireland 1st Place Award Presentation (2025)|Huawei Tech Arena Ireland 1st Place Award Plaque (2025)|My First PhD Poster at the UCD PhD/MSc by Research Poster Presentation (2024)|UCC AI Quest Award Presentation (2024)|Dublin Tech Summit (2024)|George Boole Statue, University College Cork (2024)|MSc Graduation, Carnegie Mellon University (2023)|CMU Social Feature for the Highest-Ranked Rwandan Team at Umoja Hack (2022)|CMU-Africa Social Event (2022)|RISE Initiative Leadership Bootcamp (2019)|Winner, Etisalat Innovation Moment for Etisalat Merit Awardees (2016)|Etisalat Merit Award Presentation (2016)|Etisalat Merit Award Presentation (2015)" | split: "|" %}

<div class="gallery-section" id="gallery">
  <h2 class="gallery-heading">Moments along the way</h2>
  <p class="gallery-nudge">👉 Walk with me — swipe, drag, or nudge through my journey.</p>
  <swiper-container
    class="photo-swiper"
    init="false"
    effect="coverflow"
    observer="true"
    observe-parents="true"
    grab-cursor="true"
    centered-slides="true"
    slides-per-view="auto"
    slide-to-clicked-slide="true"
    simulate-touch="true"
    allow-touch-move="true"
    short-swipes="true"
    long-swipes="true"
    long-swipes-ratio="0.3"
    touch-ratio="1"
    touch-angle="45"
    threshold="3"
    resistance="true"
    resistance-ratio="0.65"
    coverflow-effect-rotate="25"
    coverflow-effect-stretch="0"
    coverflow-effect-depth="120"
    coverflow-effect-modifier="1"
    coverflow-effect-slide-shadows="true"
    pagination="true"
    pagination-clickable="true"
    loop="true"
    loop-additional-slides="3"
    loop-prevents-sliding="false"
    rewind="false"
    watch-slides-progress="true"
    autoplay-delay="4000"
    autoplay-disable-on-interaction="false"
    autoplay-pause-on-mouse-enter="true"
    speed="900"
    keyboard-enabled="true"
    a11y-prev-slide-message="Previous slide"
    a11y-next-slide-message="Next slide"
  >
    {% for img in carousel_images %}
      {% assign img_base = img | split: '.' | first %}
      {% assign img_extension = img | split: '.' | last | prepend: '.' %}
      <swiper-slide data-photo="{{ img }}" data-photo-index="{{ forloop.index0 }}">
        <div
          class="swiper-photo-slide{% if img == 'about_10.jpeg' %} swiper-photo-slide--lower-focus{% elsif img == 'miua_volunteer.jpeg' %} swiper-photo-slide--contain{% endif %}"
          {% if img == 'miua_volunteer.jpeg' %}style="--photo-url: url('{{ '/assets/img/' | append: img | relative_url }}');"{% endif %}
        >
          <picture>
            {% if site.imagemagick.enabled and site.imagemagick.input_formats contains img_extension %}
              <source
                srcset="{{ '/assets/img/' | append: img_base | append: '-480.webp' | relative_url }} 480w, {{ '/assets/img/' | append: img_base | append: '-800.webp' | relative_url }} 800w, {{ '/assets/img/' | append: img_base | append: '-1400.webp' | relative_url }} 1400w"
                sizes="(max-width: 480px) 94vw, (max-width: 768px) 88vw, min(820px, 70vw)"
                type="image/webp"
              >
            {% endif %}
            <img
              src="{{ '/assets/img/' | append: img | relative_url }}"
              alt="{{ carousel_captions[forloop.index0] }}"
              loading="lazy"
              fetchpriority="low"
              decoding="async"
              draggable="false"
            />
          </picture>
          <div class="swiper-slide-caption">{{ carousel_captions[forloop.index0] }}</div>
        </div>
      </swiper-slide>
    {% endfor %}
  </swiper-container>

  <p class="gallery-journey-link">
    See where these moments happened —
    <a href="{{ '/journey/' | relative_url }}">on the map <i class="fa-solid fa-arrow-right" aria-hidden="true"></i></a>
  </p>
</div>

<script>
  /* ── Deferred coverflow init ──
     Initialize after DOM layout so looped slides are placed correctly from
     the first frame. The gallery itself reveals when scrolled into view. */
  (function () {
    var el = document.querySelector("swiper-container.photo-swiper");
    var section = document.getElementById("gallery");
    if (!el || !section) return;

    var requestedPhoto = new URLSearchParams(window.location.search).get("photo");
    var started = false;

    function syncMouseDrag() {
      /* Swiper's web-component reads simulate-touch="true" from attributes, but
         on some builds the live instance ends up with mouse-drag disabled. We
         explicitly enable the three touch-related params and rebind listeners. */
      var tries = 0;
      function tryEnable() {
        if (el.swiper) {
          try {
            el.swiper.params.simulateTouch = true;
            el.swiper.params.allowTouchMove = true;
            el.swiper.params.grabCursor = true;
            el.swiper.allowTouchMove = true;
            el.swiper.update();
            if (typeof el.swiper.detachEvents === "function" && typeof el.swiper.attachEvents === "function") {
              el.swiper.detachEvents();
              el.swiper.attachEvents();
            }
            if (requestedPhoto && typeof el.swiper.slideToLoop === "function") {
              navigateToRequestedPhoto();
            }
          } catch (e) {
            /* no-op */
          }
          return;
        }
        if (tries++ < 80) requestAnimationFrame(tryEnable);
      }
      tryEnable();
    }

    /* Deep-link navigation to a specific coverflow slide.
       Reliability notes:
       - Autoplay (4 s timer) starts the moment swiper initializes, so a race
         can cancel a plain slideToLoop(target) call for anything but a few
         indices by chance. Pause autoplay up front, pin the slide across a
         few animation frames so loop duplicates are definitely placed, then
         leave autoplay paused — a user who landed on a specific photo didn't
         ask the carousel to drift away. Hover / interaction will resume it. */
    function navigateToRequestedPhoto() {
      var sanitized = requestedPhoto.replace(/[^a-zA-Z0-9_.-]/g, "");
      var target = el.querySelector('swiper-slide[data-photo="' + sanitized + '"]');
      if (!target) return;
      var targetIdx = Number(target.getAttribute("data-photo-index"));

      if (el.swiper.autoplay && typeof el.swiper.autoplay.stop === "function") {
        el.swiper.autoplay.stop();
      }

      // Pin until the swiper's realIndex actually matches the target. On
      // first init swiper may not have placed its loop duplicates yet, so
      // the first few slideToLoop() calls can silently land on the wrong
      // slide — especially for high indices near the end of the carousel.
      // Verify after every attempt and retry on a 50 ms backoff until it
      // sticks (bounded to ~1.5 s so a broken swiper build can't loop
      // forever).
      var pinAttempts = 0;
      var pinInterval = null;
      var pinTo = function () {
        try {
          el.swiper.slideToLoop(targetIdx, 0);
        } catch (e) {
          /* no-op */
        }
      };
      var tryPin = function () {
        pinTo();
        if (el.swiper && el.swiper.realIndex === targetIdx) {
          if (pinInterval) {
            clearInterval(pinInterval);
            pinInterval = null;
          }
          return true;
        }
        if (++pinAttempts >= 30 && pinInterval) {
          clearInterval(pinInterval);
          pinInterval = null;
        }
        return false;
      };
      if (!tryPin()) {
        pinInterval = setInterval(tryPin, 50);
      }

      /* Keep snapping back to the gallery until the layout settles or the
         user interacts. Late font loads and lazy-loaded images can reflow
         the page and push the gallery down after our initial scroll. On
         tight mobile viewports that leaves
         the requested photo well below the fold. We anchor on a timed
         ladder, resize-observe the body to catch anything in between, and
         honour any user scroll/touch/key as an immediate opt-out. */
      var userTookOver = false;
      var markTakeover = function () {
        userTookOver = true;
      };
      ["wheel", "touchstart", "keydown"].forEach(function (ev) {
        window.addEventListener(ev, markTakeover, { once: true, passive: true });
      });

      var scrollToGallery = function () {
        if (userTookOver) return;
        section.scrollIntoView({ block: "start" });
      };
      scrollToGallery();
      [100, 300, 700, 1400, 2500, 4000, 6000, 9000, 12000].forEach(function (delay) {
        setTimeout(scrollToGallery, delay);
      });

      if (window.ResizeObserver) {
        var ro = new ResizeObserver(function () {
          if (userTookOver) return;
          var rect = section.getBoundingClientRect();
          if (Math.abs(rect.top) > 8) scrollToGallery();
        });
        ro.observe(document.body);
        var stopRo = function () {
          try {
            ro.disconnect();
          } catch (e) {
            /* no-op */
          }
        };
        setTimeout(stopRo, 15000);
        ["wheel", "touchstart", "keydown"].forEach(function (ev) {
          window.addEventListener(ev, stopRo, { once: true, passive: true });
        });
      }

      if (document.readyState !== "complete") {
        window.addEventListener(
          "load",
          function () {
            requestAnimationFrame(function () {
              // One more enforcement pass after late layout shifts.
              tryPin();
              scrollToGallery();
            });
          },
          { once: true }
        );
      }
    }

    function pauseWhenOffscreen() {
      if (!("IntersectionObserver" in window)) return;
      var vis = new IntersectionObserver(
        function (entries) {
          entries.forEach(function (entry) {
            if (!el.swiper || !el.swiper.autoplay) return;
            if (entry.isIntersecting) {
              if (!requestedPhoto) el.swiper.autoplay.start();
            } else {
              el.swiper.autoplay.stop();
            }
          });
        },
        { threshold: 0.1 }
      );
      vis.observe(el);
    }

    function launch() {
      if (started) return;
      started = true;
      section.classList.add("is-revealed");

      /* Wait for the component and a visible layout frame before measuring
         slide widths, including the slides looped to the left of the first. */
      customElements.whenDefined("swiper-container").then(function () {
        function mount() {
          if (!section.getClientRects().length) {
            requestAnimationFrame(mount);
            return;
          }
          requestAnimationFrame(function () {
            el.initialize();
            if (el.swiper && typeof el.swiper.slideToLoop === "function") {
              el.swiper.slideToLoop(0, 0);
            }
            syncMouseDrag();
            pauseWhenOffscreen();
          });
        }
        requestAnimationFrame(mount);
      });
    }

    launch();
  })();
</script>

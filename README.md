# 🏎️ F1 Time Trial – سباق ضد الساعة

لعبة سباق فورمولا ضد الساعة (Time Trial) بواجهة عربية RTL، على حلبة مستوحاة من سوزوكا (منعطفات S، هيربن، سبون، شيكان). الهدف: تكسر أفضل زمن لفة ليك، قطاع قطاع. مفيش لعب أونلاين ولا منافسين وهميين — انت ضد الساعة بس.

> ملحوظة بصراحة: دي إعادة بناء ككود مستقل لفكرة نسخة Muse Space الأصلية عشان تشتغل بره Muse وتترفع على GitHub. الرسومات هنا **Pseudo-3D مرسومة بـCanvas 2D** (أبسط من ثلاثي الأبعاد الأصلي)، والحفظ محلي على الجهاز (`localStorage`) بدل الحفظ على السيرفر، ومفيش حسابات أو مزامنة أونلاين — الشبح (Ghost) محلي من أفضل لفة ليك على نفس الجهاز. الفرق والليفريات **خيالية أصلية** — مفيش أي شعارات F1 أو فرق أو رعاة حقيقيين.

## المميزات

- 🏁 **عدّ تنازلي** 3-2-1-GO، وتوقيت لفات لحظي مع **٣ قطاعات** ودلتا لكل قطاع (أخضر/أصفر) ودلتا لحظية قدام أفضل لفة.
- ⭐ أفضل لفة وأفضل قطاعات و**سجل آخر ١٠ لفات** محفوظة محليًا.
- 🗺️ **خريطة مصغرة** بشكل ٨ مع موقع العربية وعلامات القطاعات.
- ⚡ **ERS**: بطارية بتتفرغ مع البوست (Shift/مسافة) وبتتشحن مع الفرامل.
- 🪽 **DRS** في منطقتين على الحلبة (زر E) — بيفتح جناح العربية الخلفي ويرفع السرعة القصوى، وبيقفل مع الفرامل.
- 📷 **٣ كاميرات**: مطاردة / كوكبيت / T-Cam (زر C).
- 🎨 **٦ فرق خيالية** بألوان وليفريات مختلفة تختار منها.
- 🌿 خط سباق أخضر مقترح، وتباطؤ جامد واهتزاز لو خرجت بره التراك.
- 🔊 صوت محرك مولّد بالكود (WebAudio) حسب الـRPM، مع زر كتم.
- 👻 **شبح أفضل لفة** بيجري معاك (بيتسجل موضعه كل ٠٫١ ثانية ويتحفظ محليًا)، وتقدر تقفله من القائمة.
- 🧭 **مساعدات قيادة** اختيارية: توجيه خفيف لخط السباق وفرملة مساعدة قبل المنعطفات السريعة.
- 🎡 عجلة فيريس ومدرج رئيسي في الخلفية زي معالم سوزوكا.
- 🎮 دعم يد تحكم، وأزرار لمس على الموبايل (اللعبة مصممة للكمبيوتر أولًا).

## التحكم

| الحركة | كمبيوتر | موبايل |
|---|---|---|
| بنزين / فرامل | ⬆ ⬇ أو W/S | أزرار ⬆ 🛑 |
| توجيه | ◀ ▶ أو A/D | أزرار ◀ ▶ |
| ERS بوست | Shift أو مسافة | زر ⚡ |
| DRS | E (في مناطق DRS) | — |
| كاميرا / إيقاف / إعادة / كتم | C / P / R / M | أزرار الشاشة |

## التشغيل

افتح `index.html` في المتصفح على طول — ملف واحد مكتمل ذاتيًا، من غير أي مكتبات أو مراجع خارجية. أو انشره على GitHub Pages / Vercel كصفحة ثابتة.

## التقنيات

HTML + CSS + JavaScript + Canvas 2D (Pseudo-3D road renderer) + WebAudio، من غير أي اعتماديات.

---

## English

**F1 Time Trial** is a Formula-style time-trial racer with an Arabic RTL interface on a Suzuka-inspired circuit (S-curves, hairpin, spoon, chicane). Beat your own best lap, sector by sector — no online play, no fake rivals.

> Honest note: this is a standalone rebuild of the original Muse Space version so it runs outside Muse and can live on GitHub. Graphics are a **pseudo-3D Canvas 2D renderer** (simpler than the original 3D), saving is local (`localStorage`) instead of server autosave, and there are no accounts or online sync — the ghost is local, recorded from your own best lap on this device. All six teams/liveries are **original and fictional** — no real F1, team, or sponsor logos.

- 3-2-1-GO countdown, live lap timing with **3 sectors**, sector deltas, and a live delta vs your best lap
- Best lap / best sectors / last-10-laps history saved locally
- Figure-8 minimap with car position and sector markers
- **ERS** battery: boost with Shift/Space, harvest under braking
- **DRS** zones (press E): rear-wing flap opens, top speed rises, closes under braking
- 3 cameras (chase / cockpit / T-cam), 6 fictional teams, racing-line guide, off-track slowdown + shake
- **Best-lap ghost** racing alongside you (recorded locally, toggleable), optional **driving assists** (racing-line steering pull + corner braking assist), ferris wheel and grandstand landmarks
- Procedural WebAudio engine sound tied to RPM, with mute; gamepad support and touch buttons (PC-first)

**Controls:** arrows/WASD to drive, Shift/Space for ERS, E for DRS, C camera, P pause, R restart, M mute.

**Run:** open `index.html` in any browser — a single self-contained file with zero external references, ready for GitHub Pages or Vercel.

**Author:** Kareem Mohamed Fawzy · **License:** MIT

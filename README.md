/* ===== Zamonaviy premium ko‘rinish ===== */
:root {
  --blue: #625cf5;
  --blue-dark: #4f49dc;
  --blue-soft: #f0efff;
  --violet: #9b6bff;
  --shadow: 0 20px 60px rgba(34, 38, 91, .09);
}

body {
  background:
    radial-gradient(ellipse at 0% 10%, rgba(110, 118, 255, .13), transparent 34rem),
    radial-gradient(ellipse at 100% 35%, rgba(174, 122, 255, .12), transparent 32rem),
    #f7f8fd;
}

.hero {
  padding-top: 27px;
  background:
    radial-gradient(circle at 82% 20%, rgba(132, 115, 255, .34), transparent 21rem),
    linear-gradient(120deg, #101831 0%, #20295a 55%, #5148b8 100%);
}

.hero:before {
  width: 520px;
  height: 520px;
  right: -125px;
  top: -330px;
  border-color: rgba(255, 255, 255, .14);
  box-shadow:
    0 0 0 55px rgba(255, 255, 255, .035),
    0 0 0 110px rgba(255, 255, 255, .025);
}

.brand-mark {
  border: 1px solid rgba(255, 255, 255, .25);
  background: linear-gradient(145deg, #a49aff, #6254ec);
  box-shadow: 0 9px 26px rgba(91, 77, 230, .38);
}

.nav-tag,
.hero-chip {
  border-color: rgba(255, 255, 255, .16);
  background: rgba(255, 255, 255, .09);
  backdrop-filter: blur(12px);
}

.hero-copy p {
  color: #d8ddf6;
}

.code-art {
  border-color: rgba(255, 255, 255, .2);
  background: linear-gradient(145deg, rgba(255,255,255,.18), rgba(255,255,255,.055));
  box-shadow: 0 28px 70px rgba(5, 10, 35, .35);
  animation: floatCode 5s ease-in-out infinite;
}

@keyframes floatCode {
  0%, 100% { transform: translateY(0) rotate(3deg); }
  50% { transform: translateY(-9px) rotate(1deg); }
}

.stat,
.quiz-card,
.side-card,
.results-card {
  border-color: rgba(226, 229, 243, .9);
  box-shadow: 0 14px 40px rgba(35, 42, 90, .065);
}

.stat {
  transition: transform .2s ease, box-shadow .2s ease;
}

.stat:hover {
  transform: translateY(-3px);
  box-shadow: 0 18px 38px rgba(35, 42, 90, .1);
}

.stat-icon {
  background: linear-gradient(145deg, #eeedff, #e5e8ff);
  color: #625cf5;
}

.quiz-card {
  position: relative;
  overflow: hidden;
}

.quiz-card:before {
  content: "";
  position: absolute;
  top: 0;
  left: 35px;
  right: 35px;
  height: 3px;
  border-radius: 0 0 5px 5px;
  background: linear-gradient(90deg, #665cf5, #a66cff);
}

.topic-pill {
  background: linear-gradient(100deg, #efefff, #f5f0ff);
  color: #514bd3;
}

.option {
  border-color: #e7e9f2;
  background: linear-gradient(110deg, #fff, #fdfdff);
}

.option:hover {
  border-color: #aaa6ff;
  background: #faf9ff;
  box-shadow: 0 10px 24px rgba(98, 92, 245, .1);
}

.option.selected {
  border-color: #7069f5;
  background: linear-gradient(105deg, #f1f0ff, #fbfaff);
  box-shadow: 0 0 0 4px rgba(98, 92, 245, .09);
}

.option.selected .letter,
.option.selected .option-check {
  background: linear-gradient(145deg, #7770ff, #554ee5);
}

.btn {
  border-radius: 13px;
  transition: transform .18s ease, box-shadow .18s ease, background .18s ease;
}

.btn-primary {
  background: linear-gradient(135deg, #7770ff, #554ee5);
  box-shadow: 0 8px 20px rgba(98, 92, 245, .25);
}

.btn-primary:hover:not(:disabled) {
  box-shadow: 0 12px 25px rgba(98, 92, 245, .34);
}

.btn-secondary {
  border: 1px solid #e8e9f2;
  background: #f8f8fc;
}

.btn-finish {
  background: linear-gradient(120deg, #18244c, #343d86);
  box-shadow: 0 9px 20px rgba(26, 38, 90, .16);
}

.track {
  background: #eeeff7;
}

.bar {
  background: linear-gradient(90deg, #625cf5, #a16bff);
  box-shadow: 0 0 12px rgba(117, 100, 255, .35);
}

.navnum {
  transition: transform .15s ease, background .15s ease, border-color .15s ease;
}

.navnum:hover {
  transform: translateY(-2px);
}

.navnum.current {
  background: linear-gradient(145deg, #7770ff, #554ee5);
  border-color: #625cf5;
  box-shadow: 0 5px 13px rgba(98, 92, 245, .25);
}

.results-banner {
  background:
    radial-gradient(circle at 90% 10%, rgba(150, 130, 255, .3), transparent 16rem),
    linear-gradient(115deg, #17234d, #4c4ab4);
}

.score-circle {
  filter: drop-shadow(0 8px 18px rgba(0, 0, 0, .16));
}

.result-stat {
  transition: transform .18s ease, box-shadow .18s ease;
}

.result-stat:hover {
  transform: translateY(-3px);
  box-shadow: 0 10px 25px rgba(35, 42, 90, .07);
}

.review-item {
  transition: border-color .18s ease, transform .18s ease;
}

.review-item:hover {
  transform: translateY(-2px);
  border-color: #d7d8f5;
}

.filter-btn.active {
  background: linear-gradient(100deg, #efefff, #f5f0ff);
  border-color: #d7d4ff;
  color: #514bd3;
}

button:focus-visible,
.option:focus-within {
  outline: 3px solid rgba(98, 92, 245, .3);
  outline-offset: 3px;
}

.modal {
  animation: modalIn .2s ease-out;
}

@keyframes modalIn {
  from { opacity: 0; transform: translateY(10px) scale(.98); }
  to { opacity: 1; transform: translateY(0) scale(1); }
}

@media (max-width: 720px) {
  .hero {
    padding-top: 18px;
  }

  .quiz-card:before {
    left: 22px;
    right: 22px;
  }

  .stat,
  .quiz-card,
  .side-card,
  .results-card {
    box-shadow: 0 10px 28px rgba(35, 42, 90, .07);
  }
}

@media (prefers-reduced-motion: reduce) {
  .code-art {
    animation: none;
  }
}

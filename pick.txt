/* Daily expression picker. Same algorithm as english_reminder.py (fsm-monitor).
   Slot 0 = 2026-12-15 morning (KST). Each slot: 5 expressions chosen at random,
   never one shown in the previous 14 slots (7 days). Deterministic per slot. */
(function (root) {
  "use strict";
  var EPOCH_UTC = Date.UTC(2026, 11, 15); // 2026-12-15, a KST calendar date
  var DAY = 86400000;
  var WINDOW = 14, PER = 5;

  function rng(seed) {
    var a = seed | 0;
    return function () {
      a = (a + 0x6D2B79F5) | 0;
      var t = Math.imul(a ^ (a >>> 15), 1 | a);
      t = (t + Math.imul(t ^ (t >>> 7), 61 | t)) ^ t;
      return (t ^ (t >>> 14)) >>> 0;
    };
  }
  function seedFor(slot) { return (Math.imul(slot, 0x9E3779B1) ^ 0x85EBCA6B) >>> 0; }

  function draw(slot, count, banned) {
    var cand = [];
    for (var i = 0; i < count; i++) if (!banned[i]) cand.push(i);
    var r = rng(seedFor(slot)), n = Math.min(PER, cand.length);
    for (var k = 0; k < n; k++) {
      var span = cand.length - k;
      var j = k + Math.floor((r() * span) / 4294967296);
      var tmp = cand[k]; cand[k] = cand[j]; cand[j] = tmp;
    }
    return cand.slice(0, n);
  }

  /* Item indices for every slot 0..slot. */
  function history(slot, count) {
    var hist = [];
    for (var s = 0; s <= slot; s++) {
      var banned = {};
      for (var b = Math.max(0, s - WINDOW); b < s; b++)
        for (var q = 0; q < hist[b].length; q++) banned[hist[b][q]] = 1;
      hist.push(draw(s, count, banned));
    }
    return hist;
  }
  /* Item indices for one slot (a slot before the start date just draws freely). */
  function pickSlot(slot, count) {
    return slot < 0 ? draw(slot, count, {}) : history(slot, count)[slot];
  }

  /* KST rule: before 05:00 = previous day's evening; 05:00-14:59 = morning; 15:00+ = evening. */
  function slotAt(date) {
    var k = new Date(date.getTime() + 9 * 3600000); // shift to KST, read with UTC getters
    var h = k.getUTCHours();
    var day = Date.UTC(k.getUTCFullYear(), k.getUTCMonth(), k.getUTCDate());
    var pm;
    if (h < 5) { day -= DAY; pm = 1; } else pm = h < 15 ? 0 : 1;
    return Math.round((day - EPOCH_UTC) / DAY) * 2 + pm;
  }

  function slotInfo(slot) {
    var d = new Date(EPOCH_UTC + Math.floor(slot / 2) * DAY);
    var pm = ((slot % 2) + 2) % 2 === 1;
    return { date: d.toISOString().slice(0, 10), pm: pm,
             label: (d.getUTCMonth() + 1) + "/" + d.getUTCDate() + "(" + "일월화수목금토"[d.getUTCDay()] + ") " + (pm ? "저녁" : "아침") };
  }

  var api = { pickSlot: pickSlot, history: history, slotAt: slotAt, slotInfo: slotInfo, WINDOW: WINDOW, PER: PER };
  if (typeof module !== "undefined" && module.exports) module.exports = api;
  else root.EnglishPick = api;
})(this);

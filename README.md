# বাংলা ওয়েব লার্নিং ল্যাব

Algo Lab-এর স্টাইলে তৈরি, বাংলায় ভিজ্যুয়াল ও ইন্টারেক্টিভভাবে ওয়েব ডেভেলপমেন্ট শেখার সাইট — এখন Three.js 3D হিরোসহ প্রিমিয়াম ইন্টারফেসে।

## ক্যাটাগরি
- HTML
- CSS
- JavaScript
- PHP
- React
- Vue

WordPress আপাতত নেই।

## কাঠামো
- ৬টি ক্যাটাগরি, ১২৫টি পাঠ, ৩৭৫টি ধাপ (W3Schools সিলেবাস ধরে)
- CSS: W3Schools-এর ক্রমে ৪৭টি পাঠ — Introduction/Syntax/How To থেকে HSL, backgrounds, borders, outline, combinators, pseudo-class/element, nav/dropdown, gallery/sprites, attribute selector, counters, units/specificity/!important, calc/clamp, gradients, shadows, 3D transforms, object-fit/masking, @property, flex/grid items, 12-column, @supports ও RWD পর্যন্ত
- HTML: অ্যাট্রিবিউট, টেবিল, ফর্ম, সিম্যান্টিক ট্যাগ, মিডিয়া, Canvas, SVG, iframe/sandbox, Entities, ইনপুটের আরও ধরন, Drag-Drop, Web Storage, Geolocation
- JavaScript: variable থেকে Promise/async-await, fetch/API, Class, Scope/Closure, error handling পর্যন্ত
- PHP: স্ট্রিং, অ্যারে, $_GET/$_POST, ফাংশন/include, OOP, MySQL, Session/Cookie, File handling, লুপ, Superglobals, তারিখ-সময়, JSON/Filter/Exception
- React: JSX, ইভেন্ট, কন্ডিশনাল রেন্ডারিং, map, useState/useEffect/useRef/useMemo, Context, Routing, ফর্ম, memo/useCallback, স্টাইলিং
- Vue: v-model, v-if, v-for, ইভেন্ট, computed, কম্পোনেন্ট/props/emit, Router, Pinia, Watcher, Lifecycle, Slot/Transition
- প্রতিটি ধাপে উপরে লাইভ ইন্টারেক্টিভ ডেমো, নিচে সহজ বাংলায় ব্যাখ্যা ও কোড — কী করে, কেন ব্যবহার করতে হয়, কোন ভ্যালুতে কী হয়
- ডিফল্ট ভাষা বাংলা, উপরে টগল করে English করা যায়
- Three.js লাইভ 3D হিরো (মাউসে রেসপন্ড করে), গ্লাসমরফিজম কার্ড, স্মুথ অ্যানিমেশন; WebGL না থাকলে গ্রেডিয়েন্ট ফলব্যাক, reduced-motion-এ অ্যানিমেশন থামে
- সাইডবারে পাঠের তালিকা, প্রগ্রেস কাউন্টার, আগের/পরের নেভিগেশন, কিবোর্ড ← → সাপোর্ট

## চালানো
`index.html` ব্রাউজারে খুললেই চলবে — কোনো সার্ভার বা বিল্ড লাগে না।

- থিম: অটো → দিন (Day/Light) → রাত (Dark) টগল; সাইডবারে ক্লিক করলে ছেড়ে যাওয়া ধাপ থেকেই খোলে
- ইন্টারেক্টিভ: Algo Lab-স্টাইল স্টেপ অ্যানিমেশন, ডেমো কার্ডে 3D tilt, CSS-এ ঘূর্ণায়মান 3D কিউব

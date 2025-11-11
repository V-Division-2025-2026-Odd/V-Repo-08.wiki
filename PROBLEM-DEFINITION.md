<html>
<body>
<!--StartFragment--><h2 data-start="292" data-end="320"><strong data-start="295" data-end="320">3. Problem Definition</strong></h2>
<div class="_tableContainer_1rjym_1"><div tabindex="-1" class="group _tableWrapper_1rjym_13 flex w-fit flex-col-reverse">
Sl. No | Questions | Answers | Objectives | Functions | Constraints
-- | -- | -- | -- | -- | --
1 | Should the bot solve a real problem? | Yes, it must detect obstacles and avoid them | Yes | Yes | -
2 | What is the maximum size of the bot? | Below 1.5 × 1.5 × 1.5 ft | - | - | Yes
3 | Can the bot work without internet? | Yes, it works fully offline | Yes | Yes | -
4 | Continuous working duration? | Minimum 2–3 hours | - | - | Yes
5 | Command handling capacity? | Fully automatic, no manual commands | Yes | Yes | -
6 | Can the bot detect presence/activity? | Yes, it detects obstacles using ultrasonic sensor | - | Yes | -
7 | How should the bot respond? | By changing direction and raising a flag | Yes | Yes | -
8 | Response time? | Immediate reaction (no delay) | Yes | Yes | -
9 | Estimated cost? | Under ₹2000 | - | - | Yes
10 | Portability requirement? | Yes, portable and lightweight | Yes | - | -
11 | Alerts or notifications? | Visual flag movement to show obstacle detected | Yes | Yes | -
12 | Movable or stable? | Robot is movable | Yes | - | -
13 | Decision-making level? | Pre-programmed logic only, not AI | Yes | Yes | Yes
14 | Automatic or manual? | Fully automatic | Yes | - | -
15 | Environment support? | Indoor smooth surface | Yes | - | Yes
16 | Interaction type? | Physical movement feedback (flag) | Yes | Yes | -
17 | How does the bot engage users? | Shows mechanical flag movement when detecting obstacles | Yes | Yes | -

</div></div>
<hr data-start="1888" data-end="1891">
<h3 data-start="1893" data-end="1915"><strong data-start="1897" data-end="1915">3.1 OBJECTIVES</strong></h3>
<ul data-start="1917" data-end="2240">
<li data-start="1917" data-end="1969">
<p data-start="1919" data-end="1969">To create a simple and low-cost autonomous robot</p>
</li>
<li data-start="1970" data-end="2014">
<p data-start="1972" data-end="2014">Detect obstacles using ultrasonic sensor</p>
</li>
<li data-start="2015" data-end="2059">
<p data-start="2017" data-end="2059">Avoid collision by reversing and turning</p>
</li>
<li data-start="2060" data-end="2139">
<p data-start="2062" data-end="2139">Raise flag using <strong data-start="2079" data-end="2097">gear mechanism</strong> to visually indicate obstacle detection</p>
</li>
<li data-start="2140" data-end="2186">
<p data-start="2142" data-end="2186">Fully automatic operation without internet</p>
</li>
<li data-start="2187" data-end="2240">
<p data-start="2189" data-end="2240">Beginner-friendly design, easy to build &amp; operate</p>
</li>
</ul>
<hr data-start="2242" data-end="2245">
<h3 data-start="2247" data-end="2270"><strong data-start="2251" data-end="2270">3.2 CONSTRAINTS</strong></h3>
<ul data-start="2272" data-end="2514">
<li data-start="2272" data-end="2304">
<p data-start="2274" data-end="2304">Budget must be <strong data-start="2289" data-end="2304">under ₹2000</strong></p>
</li>
<li data-start="2305" data-end="2342">
<p data-start="2307" data-end="2342">Size must be <strong data-start="2320" data-end="2342">under 1.5 × 1.5 ft</strong></p>
</li>
<li data-start="2343" data-end="2388">
<p data-start="2345" data-end="2388">Must run <strong data-start="2354" data-end="2388">minimum 2–3 hours continuously</strong></p>
</li>
<li data-start="2389" data-end="2427">
<p data-start="2391" data-end="2427">Fully offline (no internet required)</p>
</li>
<li data-start="2428" data-end="2468">
<p data-start="2430" data-end="2468">Works best on <strong data-start="2444" data-end="2468">flat indoor surfaces</strong></p>
</li>
<li data-start="2469" data-end="2514">
<p data-start="2471" data-end="2514">Simple pre-programmed logic (not AI-driven)</p>
</li>
</ul>
<hr data-start="2516" data-end="2519">
<h3 data-start="2521" data-end="2542"><strong data-start="2525" data-end="2542">3.3 FUNCTIONS</strong></h3>
<ul data-start="2544" data-end="2815">
<li data-start="2544" data-end="2574">
<p data-start="2546" data-end="2574">Moves forward autonomously</p>
</li>
<li data-start="2575" data-end="2620">
<p data-start="2577" data-end="2620">Detects obstacles using ultrasonic sensor</p>
</li>
<li data-start="2621" data-end="2667">
<p data-start="2623" data-end="2667">Stops, reverses, and turns to avoid object</p>
</li>
<li data-start="2668" data-end="2727">
<p data-start="2670" data-end="2727">Raises and lowers flag using <strong data-start="2699" data-end="2725">servo + gear mechanism</strong></p>
</li>
<li data-start="2728" data-end="2769">
<p data-start="2730" data-end="2769">Indicates obstacle detection visually</p>
</li>
<li data-start="2770" data-end="2815">
<p data-start="2772" data-end="2815">Restarts movement after avoiding obstacle</p>
</li>
</ul>
<hr data-start="2817" data-end="2820">
<h3 data-start="2822" data-end="2852"><strong data-start="2826" data-end="2852">3.4 PROBLEM DEFINITION</strong></h3>
<p data-start="2854" data-end="3421">The goal is to design and build a <strong data-start="2888" data-end="2935">low-cost autonomous obstacle-avoiding robot</strong> that uses an <strong data-start="2949" data-end="2958">ESP32</strong> and an <strong data-start="2966" data-end="2987">ultrasonic sensor</strong> to detect objects and change direction without user input.<br data-start="3046" data-end="3049">
The bot also includes a <strong data-start="3073" data-end="3102">gear-based flag mechanism</strong> that raises the flag whenever an obstacle is detected, providing a visual response.<br data-start="3186" data-end="3189">
The system should be portable, operate offline, work continuously for <strong data-start="3259" data-end="3272">2–3 hours</strong>, and stay within a <strong data-start="3292" data-end="3308">₹2000 budget</strong>.<br data-start="3309" data-end="3312">
The robot will follow <strong data-start="3334" data-end="3358">pre-programmed logic</strong>, be easy to operate, and function smoothly on indoor surfaces.</p>
<!--EndFragment-->
</body>
</html>
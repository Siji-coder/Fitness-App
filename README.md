# Daily Fit Plan

A personalised daily home workout and Indian meal planner that runs in your browser. Enter your body details, goal and health conditions, and it builds a 15-day workout cycle and a daily meal plan made for you. No sign-up, no app install, and your data stays on your own phone.

**Live app:** https://YOUR-USERNAME.github.io/daily-fit

## Features

- **Quick setup:** an 8-step, about one-minute setup with big tap-to-choose cards: goal, body, activity, workout style, food, health and extras. Edit it any time from Profile.
- **Goals:** lose fat, tone up, build lean muscle (whole body), gain healthy weight, or stay healthy. Each goal changes the workout split, sets, tempo, rest and meals.
- **Lean Builder program:** a push, legs, pull and full-body split with 3–4 sets, a slow 3-1-1 tempo and 90-second rests, plus high-protein meals and a post-workout snack.
- **Gym mode:** choose Home or Gym in setup. Gym users get a push, legs, pull and full-body split with barbell, dumbbell, cable and machine exercises (squat, deadlift, bench press, lat pulldown, rows, leg press, hip thrust and more), with rep ranges set by goal.
- **Weight log and auto-progression:** log kg × reps for every set. The app shows last session's numbers and suggests today's weight: more weight when you hit the top of the range, the same weight when you're close, or less when it was too hard. The Program tab tracks each lift's progress and estimated 1-rep max.
- **Professional program view:** every exercise shows sets, reps, tempo, rest, coach notes and easier and harder versions. Switch between a card view and a printable-style program sheet.
- **Program tab:** your program overview, who it's for, what you need, the full 15-day schedule, how to read the plan, how you'll progress, and a strength check every 15 days that tells you when to level up.
- **Daily targets:** estimated calories, protein, water and BMI, with safe limits so calories never drop too low.
- **15-day workout cycle:** lower body, upper body, full body, walking and rest days that repeat every 15 days, with more rounds in the second week.
- **Smart core training:** core work rotates daily (stability, side core and hips, glutes and back, breathing and mobility), uses harder moves at higher fitness levels, and adjusts rounds to your goal.
- **Belly-gap rehab in 3 stages:** for diastasis recti or postpartum recovery, core work moves from reconnect to build to strengthen as you update your gap width.
- **Health-aware exercise choices:** moves are swapped automatically for diastasis recti and postpartum recovery, knee pain, lower back pain, high blood pressure, pregnancy, breastfeeding and age 60+.
- **Camera form check:** tap "Check form" on squats, push-ups, bridges, lunges, planks and hip hinges (deadlift, Romanian deadlift). The camera counts your reps, draws your skeleton, and gives live voice and on-screen corrections ("go lower", "keep your chest up", "lift your hips"). It ticks the exercise off when you reach your target. Depth and posture targets adapt to each person (age 60+, knee pain, back pain, belly gap, beginner level), users can choose a gentle, standard or full range, and an "It hurts" button stops the session and suggests a safer version. Pose detection runs on the device with Google MediaPipe, so video is never uploaded.
- **Trainer mode (camera + tempo):** form check also counts your tempo out loud ("Down… Hold… Up") with a live tempo badge, measures how long each rep's lowering takes ("Lowering 2.8 s, aim 3 s") and says "Slower on the way down" when you rush. A set timer runs, and between sets a full-screen rest countdown leads into "Set 2. Go!". From a guided workout, "Train with camera" coaches the current set and moves you on when you finish.
- **Beginner-friendly demos:** each exercise has an animated figure showing the movement, simple form cues and a link to a video.
- **Meal plans with options:** South Indian, North Indian or simple everyday menus for vegetarian, egg or non-vegetarian diets. Every meal shows a suggestion with exact quantities (for example "2 idli + 1 bowl sambar + 1 boiled egg"), its calories and protein, and several other options to choose from. Portions scale to your calorie target.
- **Food log:** add what you actually ate from a list of 100+ common foods, or type your own food and its calories. The app totals the calories and protein you've eaten against your daily target.
- **Prep tonight:** see tomorrow's plan the evening before, with a list of what to soak or prepare.
- **Travel mode:** a 15-minute hotel-room workout and tips for eating out.
- **Craving rescue:** healthier sweet and salty swaps, adjusted for diabetes and high blood pressure.
- **Guided workout mode:** tap Start workout for a full-screen session, one exercise at a time, with a running workout clock and set timer. It includes automatic rest timers with countdown beeps, a tempo coach that counts "down, hold, up" for each rep, hold timers with "switch sides" cues, voice and vibration prompts, in-session weight logging and form check, and the screen stays awake. A live calorie counter runs during the session, and the summary screen shows estimated calories burned (based on MET values, your weight and active versus rest time), minutes, exercises, sets and kg lifted. Rest times are set by level and goal (for example 75, 60 and 45 sec for beginner, intermediate and advanced toning).
- **Daily energy check-in:** tap Low, Okay or Great. Low turns the day into an Easy day (fewer exercises and sets, plus a cool-down stretch), and Great adds a bonus set. A "Short on time?" button starts a timed 5-minute workout that still counts.
- **Kind habits:** a streak freeze forgives one missed day a week, a friendly "Welcome back" offers an easy restart after 3 or more days away, and you set a weekly goal (1–7 workouts) with progress dots.
- **Grow your coconut palm:** earn points for workouts, meals ticked, hitting your water goal and checking in. Your palm grows through 9 stages, from coconut seed to sprout, young palm, flowering palm, palm with coconuts and coconut grove. A tap-to-fill water tracker sits in the meals card.
- **Streaks and badges:** a day streak (scheduled rest days don't break it), best streak, workouts and guided minutes, plus 10 badges such as First workout, 7-day streak, Full cycle, Lifter and Form focused, with unlock pop-ups.
- **Progress tracking:** tick off exercises and meals, and watch the daily ring and 15-day strip fill up.
- **Family profiles:** keep separate plans for several people on one device.
- **Works everywhere:** phone-first design that also works on desktop, with light and dark modes.

## App layout

- **Today:** a light overview with your palm and weekly goal, the energy check-in, today's workout card (Start, 5-minute option, progress) and a meals card (next meal with "I ate this", calories so far, water).
- **Workout:** the full session, with cards or program sheet view, form check and guided mode.
- **Meals:** the full meal timeline with options, food log and craving swaps.
- **Program:** your program overview, schedule, strength check, lift progress and achievements.
- **Profile:** edit your setup. Travel mode is a switch at the top of the screen.

## How to use

1. Open the live app on your phone.
2. Fill in your profile and tap **Save and show my plan**.
3. Tick exercises and meals as you go. Tap **Tomorrow** in the evening to see what to prep.
4. Add it to your home screen from the browser menu (**Add to Home Screen**) so it opens like an app.

## Privacy

There's no server, account or tracking. Profiles and progress are saved only in your own browser's local storage, and nothing is sent anywhere. If you clear your browser data or switch to another device, you'll need to set up your profile again.

## Tech

- A single `index.html` file with plain HTML, CSS and JavaScript, and no frameworks or build step.
- Exercise figures are hand-built animated SVG.
- Form check uses MediaPipe Pose Landmarker (Tasks Vision) in the browser, with joint-angle rules for rep counting and form feedback.
- Calorie estimates use the Mifflin–St Jeor equation.
- Hosted free on GitHub Pages.

To run it locally, download `index.html` and open it in any browser.

## Disclaimer

This app gives general fitness and nutrition guidance. It is not medical advice. Calorie numbers are estimates. If you have a health condition, are pregnant, or feel pain, dizziness or chest discomfort, check with your doctor or physiotherapist before starting. The plan is for adults 18 and over.

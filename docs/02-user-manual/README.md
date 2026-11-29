# D2: User Manual (draft)

**NutriSync-RAG**: log workouts, record GPS activities, and estimate the nutrition of a meal by typing what you ate.

> **Status.** The steps and screenshots below are real and use the demo accounts only (sample data). The guidelines also ask for the school page layout (10 to 25 pages, PDF). Retake the screenshots in `images/` from the final deployed site with `npm run screenshots` in the `e2e/` folder before exporting the PDF. Password reset is not available in the app.

## 1. Introduction

NutriSync-RAG helps athletes keep training and eating in one place.

- **Athletes** log strength workouts, record runs, walks, rides and hikes with GPS, estimate meals, keep a food log, and see a daily calorie target that follows their activity.
- **Coaches** (administrators) manage the built-in exercise library, review the meal-scanner history, browse the food database and moderate the community feed.

Meal results are **estimates made by a computer** from food tables. Check them before you save.

## 2. Getting started

**Address:** https://nutrisync-one.vercel.app. It works in current Chrome, Edge, Firefox and Safari, on a phone or a computer.

**Create an account.** On the sign-in page, tap **Create athlete account**, enter your name, email, a password of at least 8 characters (twice), your weight and daily calorie goal, then press **Complete Profile & Launch**. New accounts are always athletes.

![Register](images/02-register.png)

**Sign in.** Enter your email and password and press **Sign In to Account**. After 5 wrong attempts in a minute you must wait a minute before trying again.

![Login](images/01-login.png)

**Demo accounts** (sample data only):

| Role | Email | Password |
| :--- | :--- | :--- |
| Athlete | `athlete@nutrisync.com` | `Password123!` |
| Coach | `admin@nutrisync.com` | `Password123!` |

The **Quick Demo Login** buttons on the sign-in page (Athlete Yuri, Coach Rinante) sign you in as either one. After signing in on a tablet or computer, the "Demo: Athlete / Coach" switch in the top bar changes between them.

**On a phone.** Pages fit a 360 px screen. The five main pages are in the bar at the bottom, Community opens from the round button, and the full menu (with the Coach Dashboard for coaches) opens from the top-left icon.

**Light or dark.** The app follows your phone's light or dark setting. Tap the moon or sun icon in the top bar to switch; your choice is remembered on that device.

![Login on a phone](images/10-login-phone.png)

## 3. Athlete guide

### 3.1 Dashboard

The first page after signing in shows your calorie and macro targets for today, adjusted for the activity you recorded.

![Dashboard](images/03-dashboard.png)

![Dashboard in dark mode on a phone](images/13-dashboard-dark-phone.png)

### 3.2 Log a workout

1. Open **Workouts**.
2. Pick an exercise, or start from a saved routine.
3. Add sets with weight and repetitions; the page shows what you lifted last time.
4. Finish the workout. A set heavier than any you have logged before for that exercise is marked as a **personal record**.

![Workouts](images/04-workouts.png)

### 3.3 Record and review activities

1. Open **Record Activity** and allow location access when the browser asks. Choose Run, Walk, Ride or Hike, wait until GPS is ready, and press **Start**. (**Demo mode** simulates an activity for trying the app indoors.)
2. Press **Pause** and then **Finish**, name the activity, and choose whether to share it with the community.
3. Your activities are listed below the recorder. **Select one to open its detail page**: route, distance, time, pace or speed, elevation gain and estimated energy.
4. On the detail page you can delete your own activity (you are asked to confirm).

![Activities](images/05-activities.png)

![Activity detail](images/06-activity-detail.png)

Energy is estimated from distance, time and body weight. Heart rate is not used.

### 3.4 Estimate a meal (Smart Meal Scanner)

1. Open **Smart Meal Scanner**.
2. Type what you ate in English (Filipino dish names and words like "kanin" also work), with amounts if you know them: `chicken adobo with 1 cup rice and a boiled egg`, `200g grilled chicken breast`, `2 pandesal and 1 cup oatmeal`. Press **Analyze meal**.
3. The page lists each food it found, the amount in grams and the calories. Change the grams, or remove a food that is wrong. Foods it could not find are marked "We couldn't find this food" and add nothing.
4. Read the totals. A note reminds you that this is a machine-generated estimate.
5. Press **Looks right — save to food log** to save it.

![Meal scanner result](images/07-meal-scanner-result.png)

**Photo (when the server has a vision key).** Press **Take or upload a photo**, add an optional note, and press **Analyze meal**. A vision model names the foods and guesses the amounts; the page then shows the same editable list. When the analysis finishes, a green message at the top of the results says "Photo analyzed" and how many foods were found. Photo amounts are rough guesses, so check the grams. If the host has not set it up, you will see "Photo analysis is not configured on this server" and can type your meal instead.

**Photo and note together.** What you type counts more than what the photo shows:

- Amounts you type replace the amounts guessed from the photo (`1 cup rice`, `I only had 120g adobo`).
- Foods you name are added even if they are not in the photo (`plus a glass of buko juice`).
- Foods you say you did not eat are left out (`no egg`).
- If the photo cannot be read, or shows no food, your typed meal is analyzed instead and a warning message tells you so.

Tips: write amounts like `1 cup`, `200g`, `3 oz` or `2 slices`. If you give no amount, one standard serving is assumed. Foods that are not in the Philippine or USDA tables will not be found.

![Meal scanner on a phone](images/11-scanner-phone.png)

### 3.5 Food log

**Daily Food Log** lists the meals you saved. The totals at the top are for today only. You can add a meal by hand (title, calories, protein, carbs, fat) and delete meals you no longer want.

![Food log](images/08-nutrition-log.png)

### 3.6 Community

The feed shows public workouts, activities and posts, newest first. Filter by type, give kudos, comment, or share a short post. Other people's private items never appear here, and their routes do not show the first and last 200 m.

![Community](images/09-community.png)

## 4. Coach / administrator guide

Sign in with a coach account. A **Coach Dashboard** item appears in the menu. It has these tabs:

1. **Exercise Library:** search and manage the built-in exercises everyone can use.
2. **AI Scan History:** the 30 most recent meal estimates with input, score, time taken and which embedding was used.
3. **Food Database:** search the Philippine (FNRI) and USDA foods the scanner uses.
4. **Capstone Credits:** the project's academic details and credits.

Coaches can also delete any post in the Community feed for moderation.

![Coach dashboard](images/12-coach-dashboard.png)

*Note:* verifying an athlete's personal record exists in the API (`PATCH /api/v1/workout-sets/{id}/verify`) but there is no screen for it yet.

## 5. Troubleshooting and FAQ

| Problem | What to do |
| :--- | :--- |
| "Too many login attempts" | Wait one minute and try again. |
| The site does not open | Check your connection and try again. If it still fails, contact support. |
| A food was not found by the scanner | Try a simpler name ("rice", "fried egg"), or add it by hand in the Daily Food Log. |
| The calories look wrong | Check the grams. The scanner assumes one serving when you give no amount. |
| Location does not work | Allow location for the site in the browser; GPS needs HTTPS. |
| I forgot my password | Password reset is not available yet. Ask the project team. |

## 6. Contact and support

**[PEOPLE]** Add the team's support email and the instructor's name here.

# Exo Repo

A mobile-first prototype for finding an Attica outing based on your mood, appetite, budget, group size, and the day you are planning for.

## Run locally

Open `index.html` in a browser, or serve this directory with a local static web server:

```sh
python3 -m http.server 8000
```

Then visit `http://localhost:8000`.

## Flow and features

1. Sign up with a username, email, password, and region in Attica, or choose **Log In** for a returning profile.
2. Choose a date, mood, appetite, budget, and group size.
3. Browse matching categories by estimated fullness, reverse the sort order, and choose one with **I'm going here**.
4. Use the bottom navigation to explore places and crowd levels in your selected region, search or filter venues, view place details, save places, and manage your daily plan.
5. On the login screen, use **Forgot Password?** to simulate a reset for a saved account. After confirming the account email, set a new password and use it to sign in.
6. Open **For You** to see recommendations sorted first by categories you explicitly choose with **I'm going here** or places you add to your plan, then by today's mood, appetite, budget, and region. Browsing, saving, or viewing details does not affect the interest signal.
7. Open **Friends** to invite another saved account by username, accept or decline friend requests, and create shared activity proposals. Friends can vote on the proposed categories; all group activity data is synchronized between profiles stored in the same browser.
8. Use **Share plan** in **My plan** or on a shared activity to open the device's share sheet and send the final plan to social media or messaging apps. Browsers without native sharing copy the plan text so it can be pasted elsewhere.

The app keeps its original categories and includes Escape Rooms, Cinemas (Movie Theaters), Theaters (Live Plays), Mezedopoleia / Koutoukia, Chill Drink Spots, Nightclubs / Nightlife, Bowling & Billiard Halls, and Board Game Cafes. Places can belong to both an original category and a more specific category.

This is a front-end demo only. It does not provide secure authentication or connect to live venue/crowd data. Profile details, preferences, saved places, plans, friend requests, shared activities, passwords, and recommendation interest counts are stored in browser `localStorage` so returning users can continue where they left off. Friend invitations and group votes only work between profiles stored in the same browser. Password reset is simulated and does not send email; do not use real credentials. Venue and fullness data are examples.

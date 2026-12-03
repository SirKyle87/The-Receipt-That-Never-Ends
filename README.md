Definitely Necessary Receipts, Inc.

An absurdist clicker game built with Drafter, a Python library for making websites.

You work for a company whose only product is proof that the company exists. Your boss has one instruction: print receipts. Do not ask why. Print receipts, buy increasingly ridiculous upgrades, and keep going until you can print The Receipt for Everything.

Purpose

This site is a fun, creative clicker game. It was built as a Drafter final project, so it also demonstrates dataclasses, routes, user input, conditionals, loops, and unit testing.

Running the site
Make sure Drafter is available (pip install drafter if you are running locally).
Run the file:
python receipt_game.py
Open the address Drafter prints (usually http://localhost:8000).

If you are using the course's browser-based Drafter environment, paste or load receipt_game.py and run it there.

When the program starts, it runs all unit tests first. If a test fails, an AssertionError is raised before the site launches.

How to play
On the Factory page, press PRINT RECEIPT to earn money.
Visit the Shop to buy upgrades that increase the money you earn per click.
Check Settings to name your company, pick a department, and turn company memos on or off.
Earn $500,000 in lifetime revenue to print the Receipt for Everything and win.
After winning, you can view your final statistics, keep playing in endless mode, or start over.
Upgrades

Each copy of an upgrade costs 15% more than the previous copy.

Upgrade	Base price	Bonus per click
Slightly Better Printer	$10	+$1
Suspiciously Long Paper	$50	+$5
Unpaid Intern	$150	+$10
Printer Farm	$500	+$40
Accounting Department	$2,000	+$150
Time-Travel Receipt	$8,000	+$600, then +$200 more with every copy owned
Universal Paper Roll	$30,000	+$2,500, then +$1,000 more with every copy owned

The two most expensive upgrades scale: each copy you buy gives a bigger bonus than the one before it.

Ranks and departments

Your rank is based on lifetime earnings:

Lifetime earnings	Rank
$0	Humble Cashier
$1,000	Paper Pusher
$25,000	CEO of Nothing
$100,000	Supreme Receipt Officer

Departments are chosen in Settings and unlock as you earn:

Department	Unlocks at
Business	$0
Big Business	$5,000
Bigger Business	$50,000
Pages and routes
Route	Type	What it does
index	Page	Factory page: balance, rank, latest memo, print button, progress bar
print_receipt	Action	Adds money and a click, updates the memo, and checks for victory
shop_page	Page	Lists every upgrade with its price, effect, and Buy button
buy_upgrade	Action	Buys an upgrade if the player can afford it
stats_page	Page	Lifetime earnings, clicks, upgrades bought, and progress to the goal
receipt_history	Page	Purchased upgrades formatted like a receipt
settings_page	Page	Company name, department, and memo toggle
save_settings	Action	Saves the settings; the department only changes if it is unlocked
info_page	Page	How to play
reset_page	Page	Asks for confirmation before erasing progress
game_reset	Action	Starts a fresh game
victory_page	Page	The final "TRANSACTION COMPLETE" receipt
Code overview
Dataclasses

Upgrade: one item in the shop.

Field	Type	Purpose
name	str	Name shown in the shop
description	str	Joke description
base_cost	int	Price of the first copy
click_bonus	int	Dollars per click from the first copy
bonus_growth	int	Extra dollars each later copy gives (0 for no scaling)
times_bought	int	Copies owned; changed when the player buys
purchase_memo	str	Joke shown after buying

State: everything the game remembers.

Field	Type	Purpose
money	int	Spendable dollars
total_earned	int	Lifetime dollars (used for ranks, unlocks, and winning)
total_clicks	int	Receipts printed
money_per_click	int	Dollars earned per click
company_name	str	Chosen by the player
department	str	Chosen by the player, locked behind earnings
show_milestones	bool	Whether company memos are shown
last_memo	str	Most recent message shown to the player
has_won	bool	True once the player wins
upgrades	list[Upgrade]	The shop
User input
TextBox: company name
SelectBox: department
CheckBox: show or hide company memos
Design choices
No global variables. The only module-level names are UPPER_CASE constants such as WIN_TARGET and PRICE_GROWTH_RATE. The shop is created fresh by make_upgrades().
Small helper functions. Game logic such as pricing, purchasing, ranks, and progress is kept in helpers that are easy to unit test. The routes mostly call helpers and build pages.
Loops over the shop. Because upgrades are a list of Upgrade instances, one loop draws the whole shop and another draws the receipt history.
Advanced techniques (f"{x:,}", Argument(...), and numbers like 250_000) are documented in the module docstring at the top of the file.
Adjusting the game

Tuning values are constants near the top of receipt_game.py:

WIN_TARGET: lifetime dollars needed to win (lower it to test the victory page quickly)
PRICE_GROWTH_RATE: how much each extra copy of an upgrade costs
DEPARTMENT_UNLOCKS, RANK_TITLES, MILESTONE_MEMOS: unlock amounts and text
make_upgrades(): the shop contents
Testing

Unit tests use Drafter's assert_equal and run automatically at startup through run_unit_tests(). Every route has at least one test, and so do the helper functions. No route uses randomness, so every route can be tested.

Test function	Covers
test_formatting_helpers	format_money, make_progress_bar, clean_company_name
test_upgrade_helpers	upgrade_price, can_afford, find_upgrade_index, try_purchase
test_scaling_upgrades	next_bonus, total_bonus, describe_effect, scaling purchases
test_progress_helpers	ranks, memos, goal checks, counting, receipt lines, departments
test_game_routes	every game route
test_settings_and_reset_routes	save_settings (unlocked and locked) and game_reset

Files
File	Description
receipt_game.py	The whole game: dataclasses, helpers, routes, tests, and startup
README.md	This file
CS1 Final Project 0: Pick a Problem
CS1 Final Project 1: Design
Cisc 106 Final Project 2 Dev and Deploy
CS1 Final Project 3: Feedback
CS1 Final Project 4: Update
The-Receipt-That-Never-Ends AI conversations

Video Link: [https://drive.google.com/drive/u/1/folders/1WX3fcRV-Mm4RwS01ATpW_Q9L8h26pByI](url)

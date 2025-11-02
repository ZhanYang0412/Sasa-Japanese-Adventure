Sasa — Japanese Adventure (Python + Tkinter)

Sasa — Japanese Adventure is an interactive Japanese kana-spelling learning game built entirely with Python and Tkinter GUI.
Players improve their Japanese vocabulary by assembling kana tiles in the correct order while racing against time. Earn coins, buy hints, gain lives, and unlock achievements as you progress through multiple adventure worlds.

🎮 Features

Adventure Mode with four themed worlds, each containing nine challenges.

Master Mode where one mistake ends your run — perfect for testing precision.

Review Mode to replay and correct your previous mistakes.

A built-in Notebook to view and export your study history as CSV.

A Shop to buy hints and lives with earned coins.

Achievements that reward combos, perfection, and total progress.

Optional background and button images for customization.

A pure Tkinter design — lightweight, single-file, and dependency-free.

🧠 How to Play
Start the Game

Launch the file sasa_adventure.py.

On the main menu, you’ll find:

Notebook to review your previous answers

Adventure to begin your journey

Shop to purchase items

Medals to view your unlocked achievements

Adventure Cycle

Each world contains nine Japanese words to complete. Click kana tiles to fill the empty slots in order. Press Submit to check your answer, or Reset to reshuffle the tiles. You have sixty seconds per word — faster answers earn higher scores. Every correct answer gives you score points and coins, while each mistake costs one life.

💼 Game Modes

There are three modes of play:

Normal Mode: You can make multiple mistakes until all your lives are lost.

Master Mode: A single mistake immediately ends the run.

Review Mode: Replay and correct only the words you previously got wrong.

🏪 Shop System

Spend your coins wisely to improve your progress:

Buy Hint — Costs 2 coins and grants one hint.

Buy 5 Hints — Costs 10 coins and grants five hints.

Buy +1 Life — Costs 2 coins and heals one life immediately (or saves it for the next stage).

Hints automatically correct a mismatched kana tile, while lives allow you to survive mistakes longer.

📓 Notebook & Achievements

The Notebook records all your past answers with ✓ or ✗ marks. You can export your learning progress as a CSV file named kana_results.csv.
The Medals section showcases your unlocked achievements, including:

Combo ×5 — Reach a five-hit combo in one run.

Perfect Run — Complete a world without any mistakes.

Rich Learner — Earn a total of 200 or more coins.

Scholar — Achieve 50 or more correct answers in total.

💡 Game Elements

Your progress depends on five main elements:

Coins — Earned from correct answers and used in the Shop.

Hints — Automatically fill or correct a kana tile.

Lives — Lost with each mistake; reaching zero ends the game.

Combo — Consecutive correct answers that increase your score.

Timer — Each question allows sixty seconds; remaining time adds bonus points.

🎯 Objective

Your goal is to survive through all worlds by spelling Japanese words correctly.
Manage your coins, lives, and hints strategically.
Complete every challenge, earn all achievements, and become the ultimate kana master.

🧰 Environment & Troubleshooting
Environment Requirements

Python 3.9 or later

Optional dependency: Pillow — enables PNG/JPG image display.

To install Pillow, run:

pip install pillow

Common Issues

1. GUI not launching / _tkinter error
Make sure your Python installation includes Tkinter.
If you are on Linux, install it manually:

sudo apt install python3-tk


2. Fonts displayed as squares
Install Japanese fonts to properly render kana characters.
Recommended fonts include Noto Sans JP, Noto Serif JP, Hiragino, Yu Gothic/Mincho, or Meiryo.

3. Images not showing
Ensure image files exist in the same folder as sasa_adventure.py and their names match those used in the code.
If not yet installed, add Pillow:

pip install pillow


4. High-DPI display on Windows
If the game window appears very small or blurry, adjust DPI scaling in Compatibility Settings,
or change scaling under Windows Display Settings to improve clarity.

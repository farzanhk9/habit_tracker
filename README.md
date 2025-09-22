# ⏰ Simple Habit Tracker
import datetime

habits = {}

def add_habit():
    habit = input("Enter habit name (e.g. 'Read 10 pages'): ")
    if habit in habits:
        print("⚠️ Habit already exists.")
    else:
        habits[habit] = []
        print(f"✅ Habit '{habit}' added.")

def mark_done():
    habit = input("Enter habit name to mark as done: ")
    if habit not in habits:
        print("⚠️ Habit not found.")
        return
    today = datetime.date.today().isoformat()
    if today not in habits[habit]:
        habits[habit].append(today)
        print(f"🎉 Marked '{habit}' as done for {today}.")
    else:
        print("✅ Already marked today!")

def show_progress():
    if not habits:
        print("📭 No habits yet.")
        return
    print("\n=== Habit Progress ===")
    for habit, dates in habits.items():
        print(f"- {habit}: {len(dates)} days completed ✅")

def main():
    while True:
        print("\n=== HABIT TRACKER ===")
        print("1. Add habit")
        print("2. Mark habit as done")
        print("3. Show progress")
        print("4. Exit")

        choice = input("Choose: ")
        if choice == "1":
            add_habit()
        elif choice == "2":
            mark_done()
        elif choice == "3":
            show_progress()
        elif choice == "4":
            print("👋 Exiting...")
            break
        else:
            print("⚠️ Invalid choice!")

if __name__ == "__main__":
    main()

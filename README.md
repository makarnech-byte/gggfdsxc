from pathlib import Path
import shutil

# Завдання 1: Вивести всі файли та піддиректорії поточної директорії
current_dir = Path.cwd()
print("Завдання 1. Вміст поточної директорії:")
for item in current_dir.iterdir():
    kind = "Файл" if item.is_file() else "Директорія" if item.is_dir() else "Інше"
    print(f"  {kind}: {item.name}")

print("-" * 40)

# Завдання 2: Створити нову директорію "NewFolder" у поточній директорії
Path("NewFolder").mkdir(exist_ok=True)
print("Завдання 2. Директорію 'NewFolder' створено.")

print("-" * 40)

# Завдання 3: Копіювати files/data.txt у backup/data_copy.txt
backup_dir = Path("backup")
backup_dir.mkdir(parents=True, exist_ok=True)

source_copy = Path("files") / "data.txt"
dest_copy = backup_dir / "data_copy.txt"
shutil.copy2(source_copy, dest_copy)
print(f"Завдання 3. Скопійовано '{source_copy}' у '{dest_copy}'.")

print("-" * 40)

# Завдання 4: Перейменувати files/old_data.txt на files/new_data.txt
old_file = Path("files") / "old_data.txt"
new_file = Path("files") / "new_data.txt"
old_file.rename(new_file)
print(f"Завдання 4. Перейменовано '{old_file}' на '{new_file}'.")

print("-" * 40)

# Завдання 5: Перемістити important_data.txt з поточної директорії у backup
source_move = Path("important_data.txt")
dest_move = backup_dir / source_move.name
shutil.move(str(source_move), str(dest_move))
print(f"Завдання 5. Переміщено '{source_move}' у '{dest_move}'.")

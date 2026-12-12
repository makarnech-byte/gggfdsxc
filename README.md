from pathlib import Path
import shutil

current_dir = Path.cwd()
for item in current_dir.iterdir():
    kind = "Файл" if item.is_file() else "Директорія" if item.is_dir() else "Інше"
    print(f"{kind}: {item.name}")

Path("NewFolder").mkdir(exist_ok=True)

backup_dir = Path("backup")
backup_dir.mkdir(parents=True, exist_ok=True)

source_copy = Path("files") / "data.txt"
dest_copy = backup_dir / "data_copy.txt"
shutil.copy2(source_copy, dest_copy)

old_file = Path("files") / "old_data.txt"
new_file = Path("files") / "new_data.txt"
old_file.rename(new_file)

source_move = Path("important_data.txt")
dest_move = backup_dir / source_move.name
shutil.move(str(source_move), str(dest_move))

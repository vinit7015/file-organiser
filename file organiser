import os
import shutil

def organize_files(folder_path):
    for filename in os.listdir(folder_path):
        file_path = os.path.join(folder_path, filename)

        if os.path.isdir(file_path):
            continue

        file_ext = filename.split('.')[-1].lower()
        ext_folder = os.path.join(folder_path, file_ext)

        if not os.path.exists(ext_folder):
            os.makedirs(ext_folder)

        shutil.move(file_path, os.path.join(ext_folder, filename))

    print("Files organized successfully!")

if __name__ == "__main__":
    folder = input("Enter the folder path to organize: ")
    organize_files(folder)

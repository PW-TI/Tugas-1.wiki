Perintah untuk git 

C:\Windows\system32>**D:**

D:\>**cd web**

D:\web>**git clone https://github.com/jihadul4kbar/Tugas-1.git**

Cloning into 'Tugas-1'...
remote: Enumerating objects: 29, done.
remote: Counting objects: 100% (29/29), done.
remote: Compressing objects: 100% (26/26), done.
remote: Total 29 (delta 11), reused 1 (delta 0), pack-reused 0
Receiving objects: 100% (29/29), 7.45 KiB | 87.00 KiB/s, done.
Resolving deltas: 100% (11/11), done.

D:\web>**cd Tugas-1**

D:\web\Tugas-1>**git status**

On branch main
Your branch is up to date with 'origin/main'.

Changes not staged for commit:
  (use "git add <file>..." to update what will be committed)
  (use "git restore <file>..." to discard changes in working directory)
        **modified:   cv.html**


Untracked files:
  (use "git add <file>..." to include in what will be committed)
        **img/**

no changes added to commit (use "git add" and/or "git commit -a")

D:\web\Tugas-1>**git add ***

D:\web\Tugas-1>**git commit -m "modifikasi cv.html"**

[main d6c5648] modifikasi cv.html
 2 files changed, 32 insertions(+), 1 deletion(-)
 rewrite cv.html (100%)
 create mode 100644 img/me.png

D:\web\Tugas-1>**git push**

Enumerating objects: 7, done.
Counting objects: 100% (7/7), done.
Delta compression using up to 4 threads
Compressing objects: 100% (4/4), done.
Writing objects: 100% (5/5), 38.41 KiB | 12.80 MiB/s, done.
Total 5 (delta 1), reused 0 (delta 0), pack-reused 0
remote: Resolving deltas: 100% (1/1), completed with 1 local object.
To https://github.com/jihadul4kbar/Tugas-1.git
   a720046..d6c5648  main -> main



















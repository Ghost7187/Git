
git clone https://github.com/ВАШ_ЛОГИН/НАЗВАНИЕ_РЕПО.git
cd НАЗВАНИЕ_РЕПО
echo "Homework Git" > file.txt
git add .
git commit -m "Initial commit"
git push origin main
git checkout -b dev
echo "Changes in dev branch" >> file.
git add .
git commit -m "Add changes in dev branch"
git push origin dev

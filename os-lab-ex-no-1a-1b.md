# OS LAB EX NO: 1A,1B

## 1A COMMANDS

```bash
pwd
ls
cd OS_Practicals
ls
mkdir session_1
cd session_1
pwd
man ls
touch file1.txt
touch file2.txt
ls
echo "welcome to linux lab" >file1.txt
cat file1.txt
rm file2.txt
ls
mv file1.txt gamani.txt
ls
mkdir gamani
mv gamani.txt gamani
ls
cd gamani
ls
mv gamani.txt file1.txt
cat > file1.txt
cat file1.txt
head -n 3 file1.txt
tail -n 3 file1.txt
more file1.txt
more -3 file1.txt
```

**Note for `cat > file1.txt`:** After running that command, paste these lines and press `Ctrl + D` to save:

```text
welcome to linux
operating systhem lab
learning linux command
file systhem navigation
```

*(You may also need to press `q` to exit `man ls` and `more` before running the next command.)*

---

## 1B COMMANDS CODE

```bash
38  mkdir gamani
39  mv gamani.txt gamani
40  ls
41  cd gamani
42  ls
43  mv husna.txt file1.txt
44  cat > file1.txt
45  cat file1.txt
46  head -n 3 file1.txt
47  tail  -n 3 file1.txt
48  more file1.txt
49  more -3 file1.txt
50  date
51  date "+%d-%m-%Y"
52  date "+%H:%M:%S"
53  date "+%A"
54  date "+%B"
55  date "+%Y"
56  date "+%I:%M:%S %p"
57  cal
58  cal 11 2026
59  sudo apt install ncal
60  cal
61  cal 11 2026
62  cal 2026
63  cal -3
64  cal -y
65  who
66  who -H
67  who -q
68  who -b
69  whoami
70  echo "Welcome to Operating Systems Lab"
71  clear
72  history
mkdir -p OSLab/Session02
cd OSLab/Session02
echo -e "Welcome to Linux\nOperating Systems Lab\nLearning Linux Commands" > file1.txt
echo -e "Mango\nApple\nOrange\nBanana\nApple" > fruits.txt
echo -e "Ravi CSE\nPriya AIML\nRahul CSE\nAnjali ECE\nKiran AIML" > students.txt
wc file1.txt
wc -l file1.txt
wc -w file1.txt
wc -c file1.txt
sort fruits.txt
sort -r fruits.txt
sort -u fruits.txt
grep "CSE" students.txt
grep -n "CSE" students.txt
grep -c "CSE" students.txt
grep -v "CSE" students.txt
find . -name "*.txt"
find . -type f
find . -type d
date > output.txt
whoami >> output.txt
pwd >> output.txt
cat output.txt
ls | wc -l
cat fruits.txt | sort
cat students.txt | grep "CSE"
grep "CSE" students.txt | wc -l
cat fruits.txt | sort -u | head -n 3
cat fruits.txt | sort -u | head -n 3
cat students.txt | grep "CSE" > cse_students.txt
cat cse_students.txt
cat students.txt | grep "AIML" >> cse_students.txt
cat cse_students.txt
wc -m file1.txt
wc -L file1.txt
echo -e "50\n10\n30\n20\n40" > numbers.txt
sort -f fruits.txt
sort -n numbers.txt
sort -nr numbers.txt
grep -i "cse" students.txt
grep -w "CSE" students.txt
grep -o "CSE" students.txt
find . -name "file1.txt"
find . -iname "FILE1.TXT"
find . -type f -size +1M
find . -type f -empty
```
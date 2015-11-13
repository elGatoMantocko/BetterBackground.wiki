## Test Plan Guidelines

1. Its own identification number, descriptive title, and severity level. 
2. Set of instructions telling the tester exactly what to do. 
3. Expected result telling the tester what the system should do in response to the instructions. 

---

ID | Instructions | Expected Result | Severity
--- | --- | --- | ---
1 | Select "As text", enter "What is a galaxy?", click submit button | A progress dialog should appear | 3
2 | Repeat the steps in test 1 | The results pane should be displayed, and eventually be populated with 1 answer | 1
3 | Select "From file", click "Browse" | File explorer should open to select a file | 1
4 | From that file explorer, select a pdf file containing *only* the text "What is a galaxy?", then click submit button | A progress dialog should appear | 3
5 | Repeat the steps in test 4 | Eventually, the results pane should be populated with 1 answer | 1
6 | Select "As text", enter "What is a galaxy?", click on the "Clear button" | The "Questions" pane should be completely cleared | 3
7 | Select "From file", click "Browse", select any pdf file and confirm the selection, click "Clear" | The "File chosen" field should be completely cleared | 3
8 | Repeat tests 6 and 7, but in the Reference pane | Expected results are the same for tests 6 and 7, but in the Reference pane | 3 and 3
9 | Select "As text", enter "What is a galaxy?", click submit button | The History pane should populate with the text "What is a galaxy?" | 3
10 | Follow steps in test 1, after results arrive, click "Export PDF" | File saving dialog should appear | 2
11 | Follow steps in test 10, from the file save dialog, enter "test.pdf" and confirm | A PDF file should be saved that contains the contents of the Results pane | 2
12 | Follow steps in test 1, from the Results pane, click "Close" | The main page of the app should again become visible | 2
13 | Click "As text" from the Questions pane, enter "What is a galaxy?", click "As text" from the Reference pane, enter "A galaxy is a cluster of stars", click submit | The results pane should eventually display "A galaxy is a cluster of stars" | 2
14 | Click "As text" from the Questions pane, enter "BLAH BLAH HNNNGGGGGGGGGGGGGGGGGG", and click submit 
| An error message should be displayed stating no question marks | 3
15 | Click "From file" from the Questions pane, click "Browse", select a file that is *not* jpeg, jpg, png, bmp, or pdf | An error message should be displayed regarding unsupported file type | 3
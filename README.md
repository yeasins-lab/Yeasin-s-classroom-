# Yeasin-s-classroom-
Official platform/website for Yeasin's Classroom — providing top-quality SSC &amp; HSC English learning materials, grammar shortcuts, model tests, and interactive study guides.
<!DOCTYPE html>
<html lang="bn">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Yeasin's Classroom | Master English Hand Note</title>
    <style>
        * { margin: 0; padding: 0; box-sizing: border-box; font-family: 'Segoe UI', Arial, sans-serif; }
        body { background-color: #f0f2f5; color: #1c1e21; line-height: 1.6; }
        header { background: linear-gradient(135deg, #0d3b66, #001e3d); color: white; text-align: center; padding: 35px 15px; }
        header h1 { font-size: 2.3rem; margin-bottom: 5px; }
        header p { font-size: 1.05rem; opacity: 0.9; }

        .nav-tabs { display: flex; justify-content: center; background: #001220; flex-wrap: wrap; position: sticky; top: 0; z-index: 1000; }
        .tab-btn { background: none; border: none; color: white; padding: 12px 18px; font-size: 14px; font-weight: bold; cursor: pointer; transition: 0.3s; }
        .tab-btn:hover, .tab-btn.active { background: #f4d35e; color: #0d3b66; }

        .container { max-width: 950px; margin: 25px auto; padding: 0 15px; }
        .tab-content { display: none; }
        .tab-content.active { display: block; }

        .card { background: white; padding: 25px; border-radius: 10px; box-shadow: 0 4px 12px rgba(0,0,0,0.06); margin-bottom: 25px; }
        h2 { color: #0d3b66; border-bottom: 3px solid #f4d35e; padding-bottom: 6px; margin-bottom: 18px; font-size: 1.5rem; }
        h3 { color: #0d3b66; margin: 18px 0 10px; font-size: 1.2rem; }

        .tree-box { background: #1b263b; color: #e0e1dd; padding: 20px; border-radius: 8px; margin: 15px 0; font-family: 'Courier New', Courier, monospace; font-size: 1.05rem; white-space: pre; line-height: 1.6; overflow-x: auto; }
        
        table { width: 100%; border-collapse: collapse; margin: 15px 0; }
        table, th, td { border: 1px solid #dee2e6; }
        th, td { padding: 10px; text-align: left; }
        th { background-color: #0d3b66; color: white; }

        .quiz-box { background: #eef5fc; border: 2px dashed #0d3b66; padding: 18px; border-radius: 8px; margin: 20px 0; }
        .quiz-box h4 { color: #004085; margin-bottom: 10px; font-size: 1.1rem; }
        .quiz-option { display: block; margin: 6px 0; cursor: pointer; }

        .highlight { background-color: #fff3cd; padding: 2px 6px; border-radius: 4px; font-weight: bold; }
        .sub-page { background: #fafafa; border: 1px solid #e0e0e0; padding: 15px; border-radius: 8px; margin-top: 15px; }
        footer { text-align: center; padding: 20px; background: #001220; color: white; margin-top: 40px; }
    </style>
</head>
<body>

    <header>
        <h1>Yeasin's Classroom 📚</h1>
        <p>SSC English 2nd Paper Master Hand Note & Complete Techniques</p>
        <p><small>Concept & Authored by Yeasin Ahmed Safa (Author of <i>Road to Grammar</i>)</small></p>
    </header>

    <div class="nav-tabs">
        <button class="tab-btn active" onclick="openTab(event, 'verb-sec')">Verb</button>
        <button class="tab-btn" onclick="openTab(event, 'tense-sec')">Tense</button>
        <button class="tab-btn" onclick="openTab(event, 'connectors-sec')">Connectors</button>
        <button class="tab-btn" onclick="openTab(event, 'tag-sec')">Tag Question</button>
        <button class="tab-btn" onclick="openTab(event, 'rfv-sec')">Right Form of Verbs</button>
        <button class="tab-btn" onclick="openTab(event, 'transform-sec')">Transformation</button>
        <button class="tab-btn" onclick="openTab(event, 'writing-sec')">Writing Formats</button>
    </div>

    <div class="container">

        <!-- 1. VERB SECTION -->
        <div id="verb-sec" class="tab-content active">
            <div class="card">
                <h2>1. Verb Classification Tree</h2>
                <div class="tree-box">
*Verb*
    👇                        👇
   Finite               Non-finite
👉V1                 👉V3
👉V2                 👉V+ing
👉Aux.                👉To+V(base form)
                </div>

                <h3>Auxiliary Verb Breakdown</h3>
                <div class="tree-box">
*Auxiliary verb:*
👉Primary: 
✅Be: am,is are,was,were
✅Have: Have,has,had
✅Do: Do,does,did

👉Modal: 
Can,could,shall,should,will,would,may,might,need,dare,must,ought to,used to
                </div>

                <div class="quiz-box">
                    <h4>📝 Verb Topic Quiz</h4>
                    <p><b>Q1. "To + V(base form)" - এটি কোন ধরনের Verb?</b></p>
                    <label class="quiz-option"><input type="radio" name="qv1"> A) Finite Verb</label>
                    <label class="quiz-option"><input type="radio" name="qv1"> B) Non-finite Verb</label>
                    <label class="quiz-option"><input type="radio" name="qv1"> C) Primary Auxiliary</label>
                </div>
            </div>
        </div>

        <!-- 2. TENSE SECTION -->
        <div id="tense-sec" class="tab-content">
            <div class="card">
                <h2>2. Tense Formulas (Complete)</h2>
                <p>Tense হলো ইংরেজি গ্রামারের প্রাণ। নিচে সহজ ফরম্যাট দেওয়া হলো:</p>
                <table>
                    <tr>
                        <th>Tense</th>
                        <th>Structure</th>
                        <th>Example</th>
                    </tr>
                    <tr>
                        <td><b>Present Indefinite</b></td>
                        <td>Sub + V1 (+ s/es) + Ext</td>
                        <td>He plays cricket daily.</td>
                    </tr>
                    <tr>
                        <td><b>Present Continuous</b></td>
                        <td>Sub + am/is/are + V-ing + Ext</td>
                        <td>They are studying hard.</td>
                    </tr>
                    <tr>
                        <td><b>Present Perfect</b></td>
                        <td>Sub + have/has + V3 + Ext</td>
                        <td>I have written the note.</td>
                    </tr>
                    <tr>
                        <td><b>Past Indefinite</b></td>
                        <td>Sub + V2 + Ext</td>
                        <td>She completed the work.</td>
                    </tr>
                    <tr>
                        <td><b>Past Continuous</b></td>
                        <td>Sub + was/were + V-ing + Ext</td>
                        <td>It was raining yesterday.</td>
                    </tr>
                    <tr>
                        <td><b>Future Indefinite</b></td>
                        <td>Sub + shall/will + V1 + Ext</td>
                        <td>We will get GPA 5.</td>
                    </tr>
                </table>

                <div class="quiz-box">
                    <h4>📝 Tense Topic Quiz</h4>
                    <p><b>Q. "They have already solved the problem." - এটি কোন Tense?</b></p>
                    <label class="quiz-option"><input type="radio" name="qt1"> A) Present Indefinite</label>
                    <label class="quiz-option"><input type="radio" name="qt1"> B) Present Perfect</label>
                    <label class="quiz-option"><input type="radio" name="qt1"> C) Past Indefinite</label>
                </div>
            </div>
        </div>

        <!-- 3. CONNECTORS SECTION -->
        <div id="connectors-sec" class="tab-content">
            <div class="card">
                <h2>3. Connectors</h2>
                <p>কানেক্টরস পেজের শুরুতে একনজরে গুরুত্বপূর্ণ কানেক্টরসগুলো দেখে নাও:</p>
                <p style="margin: 10px 0;"><b>Common List:</b> And, But, Or, So, Because, Though, Although, Besides, Moreover, As a result, For example, In addition, However, On the other hand.</p>

                <!-- TOPIC WISE QUIZ BEFORE TECHNIQUE -->
                <div class="quiz-box">
                    <h4>🎯 Connectors Topic-Wise Quiz</h4>
                    <p><b>Q1. Rhedoy works hard _______ he can succeed in life.</b></p>
                    <label class="quiz-option"><input type="radio" name="qc1"> A) but</label>
                    <label class="quiz-option"><input type="radio" name="qc1"> B) so that</label>
                    <label class="quiz-option"><input type="radio" name="qc1"> C) although</label>

                    <p style="margin-top: 10px;"><b>Q2. _______ he is poor, he is very honest.</b></p>
                    <label class="quiz-option"><input type="radio" name="qc2"> A) Though</label>
                    <label class="quiz-option"><input type="radio" name="qc2"> B) Because</label>
                    <label class="quiz-option"><input type="radio" name="qc2"> C) Therefore</label>
                </div>

                <!-- CONNECTORS TECHNIQUE PAGE -->
                <div class="sub-page">
                    <h3>💡 Connectors Magic Techniques (Sub-Page)</h3>
                    <ul>
                        <li><span class="highlight">কারণ ও ফলাফল:</span> বাক্যটিতে কারণ বুঝালে <i>because, as, since</i> বসে এবং এর ফলে কিছু ঘটলে (ফলাফল) <i>so, therefore, as a result, thus</i> বসে।</li>
                        <li><span class="highlight">বৈপরীত্য (Opposite):</span> দুটি বাক্যের অর্থ বিপরীত হলে মাঝখানে <i>but, however, on the other hand</i> বসে। শুরুতে হলে <i>Though / Although</i> বসে।</li>
                        <li><span class="highlight">অতিরিক্ত তথ্য যোগ:</span> একই বিষয়ে আরও তথ্য দিতে <i>besides, moreover, in addition, furthermore</i> ব্যবহার করবে।</li>
                        <li><span class="highlight">উদাহরণ দেওয়া:</span> কোনো কিছুর উদাহরণ টানতে <i>for example, such as, for instance</i> বসে।</li>
                    </ul>
                </div>
            </div>
        </div>

        <!-- 4. TAG QUESTION SECTION -->
        <div id="tag-sec" class="tab-content">
            <div class="card">
                <h2>4. Tag Question Master Rules</h2>
                <p>Tag Question সমাধান করার মূল ফরমুলা এবং নিয়মসমূহ:</p>
                
                <div class="sub-page">
                    <h3>📌 Rules & Formulas:</h3>
                    <ul>
                        <li><b>Main Rule:</b> মূল বাক্য Affirmative হলে Tag হবে Negative <span class="highlight">(Auxiliary + n't + Subject Pronoun?)</span></li>
                        <li><b>Main Rule 2:</b> মূল বাক্য Negative হলে Tag হবে Affirmative <span class="highlight">(Auxiliary + Subject Pronoun?)</span></li>
                        <li><b>I am ...</b> থাকলে Tag হবে ➔ <span class="highlight">aren't I? / ain't I?</span></li>
                        <li><b>Let's / Let us ...</b> থাকলে Tag হবে ➔ <span class="highlight">shall we?</span></li>
                        <li><b>Let him / Let them / Let name ...</b> থাকলে Tag হবে ➔ <span class="highlight">will you?</span></li>
                        <li><b>Imperative Sentence (আদেশ, নিষেধ, অনুরোধ):</b> ➔ <span class="highlight">will you?</span></li>
                        <li><b>Everybody / Everyone / Nobody / No one / Somebody</b> থাকলে Subject Pronoun হবে ➔ <span class="highlight">they</span></li>
                        <li><b>Nothing / Anything / Everything / Something</b> থাকলে Subject Pronoun হবে ➔ <span class="highlight">it</span></li>
                    </ul>
                </div>

                <div class="quiz-box">
                    <h4>📝 Tag Question Topic Quiz</h4>
                    <p><b>Q1. "Let's make a plan," _______?</b></p>
                    <label class="quiz-option"><input type="radio" name="qtq1"> A) don't we?</label>
                    <label class="quiz-option"><input type="radio" name="qtq1"> B) shall we?</label>
                    <label class="quiz-option"><input type="radio" name="qtq1"> C) will you?</label>

                    <p style="margin-top: 10px;"><b>Q2. "Nobody phoned," _______?</b></p>
                    <label class="quiz-option"><input type="radio" name="qtq2"> A) did they?</label>
                    <label class="quiz-option"><input type="radio" name="qtq2"> B) didn't they?</label>
                    <label class="quiz-option"><input type="radio" name="qtq2"> C) did it?</label>
                </div>
            </div>
        </div>

        <!-- 5. RIGHT FORM OF VERBS SECTION -->
        <div id="rfv-sec" class="tab-content">
            <div class="card">
                <h2>5. Right Form of Verbs Techniques</h2>
                <p>অর্থ না বুঝে ১০০% সঠিক করার শর্টকাট রুলস:</p>
                <ul>
                    <li>Always, regularly, daily, usually, sometimes থাকলে ➔ <b>V1 (Present Indefinite)</b>।</li>
                    <li>Now, at this moment থাকলে ➔ <b>am/is/are + V-ing</b>।</li>
                    <li>Just, just now, already, recently থাকলে ➔ <b>have/has + V3</b>।</li>
                    <li>Yesterday, ago, long since, last night থাকলে ➔ <b>V2 (Past Indefinite)</b>।</li>
                    <li>Modal Auxiliary (can, could, may, might, must, should) এর পর ➔ <b>V1 (Base Form)</b> বসে।</li>
                    <li>Preposition (in, on, for, of, by, with, without) এর পর Verb থাকলে ➔ <b>(V + ing)</b> হয়। (তবে To এর পর V1 বসে)।</li>
                </ul>

                <div class="quiz-box">
                    <h4>📝 Right Form of Verbs Quiz</h4>
                    <p><b>Q. She went to market with a view to (buy) ______ a book.</b></p>
                    <label class="quiz-option"><input type="radio" name="qrf1"> A) buy</label>
                    <label class="quiz-option"><input type="radio" name="qrf1"> B) buying</label>
                    <label class="quiz-option"><input type="radio" name="qrf1"> C) bought</label>
                </div>
            </div>
        </div>

        <!-- 6. TRANSFORMATION SECTION -->
        <div id="transform-sec" class="tab-content">
            <div class="card">
                <h2>6. Transformation (Simple-Complex-Compound)</h2>
                <ul>
                    <li><b>TOSVA Rule:</b> Simple (too...to) ➔ Complex (so...that + Sub + cannot/couldnot + V1) ➔ Compound (very...and).</li>
                    <li><b>ISA Rule:</b> Simple (to / in order to) ➔ Complex (so that + Sub + can/could + V1) ➔ Compound (... and ...).</li>
                    <li><b>ITB Rule:</b> Simple (In spite of) ➔ Complex (Though / Although) ➔ Compound (but).</li>
                </ul>

                <div class="quiz-box">
                    <h4>📝 Transformation Quiz</h4>
                    <p><b>Q. Simple: "In spite of his poverty, he is honest." Complex?</b></p>
                    <label class="quiz-option"><input type="radio" name="qtr1"> A) Though he is poor, he is honest.</label>
                    <label class="quiz-option"><input type="radio" name="qtr1"> B) He is poor and honest.</label>
                </div>
            </div>
        </div>

        <!-- 7. WRITING FORMATS SECTION -->
        <div id="writing-sec" class="tab-content">
            <div class="card">
                <h2>7. All Social Problems Paragraph Format</h2>
                <div class="tree-box">
[TOPIC] is one of the most serious and harmful problems in our present world. It is not only a common matter in our own country but also a burning issue in many other countries across the globe. [TOPIC] is destroying our social peace, stability, and happiness. Day by day, it is spreading widely and gradually going out of our control, which is very alarming for the future of society. If this problem continues to exist, we cannot even imagine living a peaceful and happy life. It creates fear, frustration, and uncertainty among people. Though it is very difficult to remove [TOPIC] completely from society, we must not give up our efforts.
                </div>
            </div>
        </div>

    </div>

    <footer>
        <p>&copy; 2026 Yeasin's Classroom | All Rights Reserved</p>
    </footer>

    <script>
        function openTab(evt, tabName) {
            var i, tabcontent, tablinks;
            tabcontent = document.getElementsByClassName("tab-content");
            for (i = 0; i < tabcontent.length; i++) {
                tabcontent[i].style.display = "none";
                tabcontent[i].classList.remove("active");
            }
            tablinks = document.getElementsByClassName("tab-btn");
            for (i = 0; i < tablinks.length; i++) {
                tablinks[i].className = tablinks[i].className.replace(" active", "");
            }
            document.getElementById(tabName).style.display = "block";
            document.getElementById(tabName).classList.add("active");
            evt.currentTarget.className += " active";
        }
    </script>
</body>
</html>

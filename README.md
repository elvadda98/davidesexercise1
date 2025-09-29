<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Vocabulary Game: Everyday Terms</title>
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        body {
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
            background: linear-gradient(135deg, #6a93cb 0%, #a4bfef 100%);
            min-height: 100vh;
            padding: 20px;
            color: #2c3e50;
            display: flex;
            justify-content: center;
            align-items: center;
        }

        .container {
            max-width: 1000px;
            width: 100%;
            background: white;
            border-radius: 20px;
            box-shadow: 0 15px 35px rgba(0,0,0,0.2);
            overflow: hidden;
        }

        .header {
            background: linear-gradient(135deg, #4a6fa5, #6a93cb);
            color: white;
            padding: 30px;
            text-align: center;
            position: relative;
        }

        .header h1 {
            font-size: 2.5em;
            margin-bottom: 10px;
            position: relative;
            z-index: 1;
            text-shadow: 2px 2px 4px rgba(0,0,0,0.2);
        }

        .header p {
            font-size: 1.2em;
            opacity: 0.9;
            position: relative;
            z-index: 1;
        }

        .nav-buttons {
            display: flex;
            justify-content: center;
            gap: 10px;
            padding: 20px;
            background: #f8f9fa;
            flex-wrap: wrap;
        }

        .nav-btn {
            padding: 12px 24px;
            border: none;
            border-radius: 25px;
            cursor: pointer;
            font-size: 16px;
            font-weight: bold;
            transition: all 0.3s ease;
            box-shadow: 0 4px 15px rgba(0,0,0,0.1);
        }

        .nav-btn.active {
            background: linear-gradient(135deg, #4a6fa5, #6a93cb);
            color: white;
            transform: translateY(-2px);
            box-shadow: 0 6px 20px rgba(74, 111, 165, 0.4);
        }

        .nav-btn:not(.active) {
            background: white;
            color: #666;
        }

        .nav-btn:hover:not(.active) {
            background: #e9ecef;
            transform: translateY(-1px);
        }

        .game-section {
            display: none;
            padding: 30px;
            min-height: 400px;
        }

        .game-section.active {
            display: block;
            animation: fadeIn 0.5s ease-in;
        }

        @keyframes fadeIn {
            from { opacity: 0; transform: translateY(20px); }
            to { opacity: 1; transform: translateY(0); }
        }

        .word-bank {
            background: linear-gradient(135deg, #f5f7fa, #e8f4f2);
            padding: 25px;
            border-radius: 15px;
            margin-bottom: 25px;
            border: 2px solid #4a6fa5;
            box-shadow: 0 4px 15px rgba(74, 111, 165, 0.2);
        }

        .word-bank h3 {
            color: #4a6fa5;
            margin-bottom: 15px;
            text-align: center;
            font-size: 1.4em;
        }

        .word-options {
            display: flex;
            flex-wrap: wrap;
            gap: 12px;
            justify-content: center;
        }

        .word-option {
            background: linear-gradient(135deg, #4a6fa5, #6a93cb);
            color: white;
            padding: 10px 18px;
            border-radius: 20px;
            font-weight: bold;
            font-size: 16px;
            box-shadow: 0 3px 10px rgba(74, 111, 165, 0.3);
            transition: all 0.3s ease;
            cursor: default;
        }

        .word-option:hover {
            transform: translateY(-2px);
            box-shadow: 0 5px 15px rgba(74, 111, 165, 0.4);
        }

        .question {
            background: #f8f9fa;
            padding: 25px;
            border-radius: 15px;
            margin-bottom: 20px;
            border-left: 5px solid #4a6fa5;
            box-shadow: 0 4px 15px rgba(0,0,0,0.05);
        }

        .question h3 {
            color: #4a6fa5;
            margin-bottom: 15px;
            font-size: 1.3em;
        }

        .fill-blank {
            background: #fff;
            border: 2px solid #ddd;
            border-radius: 8px;
            padding: 8px 12px;
            font-size: 16px;
            margin: 0 5px;
            min-width: 120px;
            transition: border-color 0.3s ease;
        }

        .fill-blank.correct {
            border-color: #4CAF50;
            background: #e8f5e8;
        }

        .fill-blank.incorrect {
            border-color: #f44336;
            background: #ffeaea;
        }

        .options {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(200px, 1fr));
            gap: 15px;
            margin-top: 15px;
        }

        .option {
            padding: 15px 20px;
            border: 2px solid #ddd;
            border-radius: 10px;
            cursor: pointer;
            transition: all 0.3s ease;
            background: white;
            text-align: center;
            font-weight: 500;
        }

        .option:hover {
            border-color: #4a6fa5;
            transform: translateY(-2px);
            box-shadow: 0 4px 15px rgba(74, 111, 165, 0.2);
        }

        .option.selected {
            background: #4a6fa5;
            color: white;
            border-color: #4a6fa5;
        }

        .option.correct {
            background: #4CAF50;
            color: white;
            border-color: #4CAF50;
        }

        .option.incorrect {
            background: #f44336;
            color: white;
            border-color: #f44336;
        }

        .matching-container {
            display: grid;
            grid-template-columns: 1fr 1fr;
            gap: 30px;
            margin-top: 20px;
        }

        .match-column h4 {
            text-align: center;
            margin-bottom: 15px;
            color: #4a6fa5;
            font-size: 1.2em;
        }

        .match-item {
            padding: 15px;
            margin: 8px 0;
            border: 2px solid #ddd;
            border-radius: 10px;
            cursor: pointer;
            transition: all 0.3s ease;
            background: white;
            text-align: center;
            font-weight: 500;
        }

        .match-item:hover {
            border-color: #4a6fa5;
            transform: translateY(-1px);
            box-shadow: 0 4px 15px rgba(74, 111, 165, 0.2);
        }

        .match-item.selected {
            background: #e8f4f2;
            border-color: #4a6fa5;
        }

        .match-item.matched {
            background: #4CAF50;
            color: white;
            border-color: #4CAF50;
            cursor: default;
        }

        .check-btn {
            background: linear-gradient(135deg, #4a6fa5, #6a93cb);
            color: white;
            border: none;
            padding: 15px 30px;
            border-radius: 25px;
            cursor: pointer;
            font-size: 16px;
            font-weight: bold;
            margin: 20px auto;
            display: block;
            transition: all 0.3s ease;
            box-shadow: 0 4px 15px rgba(74, 111, 165, 0.3);
        }

        .check-btn:hover {
            transform: translateY(-2px);
            box-shadow: 0 6px 20px rgba(74, 111, 165, 0.4);
        }

        .reset-btn {
            background: linear-gradient(135deg, #f44336, #ff7961);
            color: white;
            border: none;
            padding: 15px 30px;
            border-radius: 25px;
            cursor: pointer;
            font-size: 16px;
            font-weight: bold;
            margin: 10px auto;
            display: block;
            transition: all 0.3s ease;
            box-shadow: 0 4px 15px rgba(244, 67, 54, 0.3);
        }

        .reset-btn:hover {
            transform: translateY(-2px);
            box-shadow: 0 6px 20px rgba(244, 67, 54, 0.4);
        }

        .feedback {
            margin-top: 15px;
            padding: 15px;
            border-radius: 10px;
            font-weight: bold;
            text-align: center;
            animation: slideIn 0.3s ease;
        }

        @keyframes slideIn {
            from { transform: translateX(-20px); opacity: 0; }
            to { transform: translateX(0); opacity: 1; }
        }

        .feedback.correct {
            background: #d4edda;
            color: #155724;
            border: 1px solid #c3e6cb;
        }

        .feedback.incorrect {
            background: #f8d7da;
            color: #721c24;
            border: 1px solid #f5c6cb;
        }

        .score {
            position: fixed;
            top: 20px;
            right: 20px;
            background: linear-gradient(135deg, #4a6fa5, #6a93cb);
            color: white;
            padding: 15px 20px;
            border-radius: 25px;
            font-weight: bold;
            box-shadow: 0 4px 15px rgba(74, 111, 165, 0.3);
            z-index: 1000;
        }

        .icon {
            font-size: 24px;
            margin-right: 10px;
            vertical-align: middle;
        }

        /* Vocabulary List Styles */
        .vocabulary-list {
            padding: 20px;
        }

        .vocabulary-item {
            margin-bottom: 25px;
            padding: 20px;
            border-radius: 10px;
            background: #f8f9fa;
            box-shadow: 0 4px 10px rgba(0,0,0,0.05);
        }

        .vocabulary-item h3 {
            color: #4a6fa5;
            margin-bottom: 10px;
            font-size: 1.4em;
            border-bottom: 2px solid #4a6fa5;
            padding-bottom: 8px;
        }

        .vocabulary-item p {
            margin-bottom: 8px;
            line-height: 1.6;
        }

        .example {
            font-style: italic;
            color: #555;
            padding-left: 15px;
            border-left: 3px solid #4a6fa5;
            margin-top: 10px;
        }

        @media (max-width: 768px) {
            .matching-container {
                grid-template-columns: 1fr;
                gap: 20px;
            }
            
            .nav-buttons {
                flex-direction: column;
                align-items: center;
            }
            
            .nav-btn {
                width: 200px;
            }
            
            .score {
                position: static;
                margin: 20px auto;
                display: block;
                width: fit-content;
            }
        }
    </style>
</head>
<body>
    <div class="score">Score: <span id="score">0</span>/22</div>
    
    <div class="container">
        <div class="header">
            <h1><i class="fas fa-book icon"></i> Vocabulary Game: Everyday Terms</h1>
            <p>Test your knowledge of these English terms!</p>
        </div>

        <div class="nav-buttons">
            <button class="nav-btn active" onclick="showSection('vocabulary')">Vocabulary List</button>
            <button class="nav-btn" onclick="showSection('fill-gaps')">Fill in the Gaps</button>
            <button class="nav-btn" onclick="showSection('matching')">Match Definitions</button>
            <button class="nav-btn" onclick="showSection('multiple-choice')">Multiple Choice</button>
        </div>

        <!-- Vocabulary List Section -->
        <div id="vocabulary" class="game-section active">
            <h2 style="text-align: center; margin-bottom: 20px; color: #4a6fa5;">Vocabulary Explanations</h2>
            
            <div class="vocabulary-list">
                <div class="vocabulary-item">
                    <h3>decrease</h3>
                    <p><strong>Definition:</strong> To become smaller or less in size, amount, intensity, or degree.</p>
                    <p><strong>Usage:</strong> Often used for numbers, quantities, or levels.</p>
                    <p class="example"><strong>Example:</strong> "The company plans to decrease its carbon emissions by 20% next year."</p>
                </div>
                
                <div class="vocabulary-item">
                    <h3>thousand</h3>
                    <p><strong>Definition:</strong> The number equivalent to the product of a hundred and ten; 1,000.</p>
                    <p><strong>Usage:</strong> A numerical term used for counting or quantifying.</p>
                    <p class="example"><strong>Example:</strong> "Over a thousand people attended the concert last night."</p>
                </div>
                
                <div class="vocabulary-item">
                    <h3>inhabitants</h3>
                    <p><strong>Definition:</strong> The people or animals that live in a particular place.</p>
                    <p><strong>Usage:</strong> Refers to the residents or population of an area.</p>
                    <p class="example"><strong>Example:</strong> "The island's inhabitants have a unique culture and traditions."</p>
                </div>
                
                <div class="vocabulary-item">
                    <h3>flat (as pianeggiante)</h3>
                    <p><strong>Definition:</strong> Having a level surface without raised areas or indentations.</p>
                    <p><strong>Usage:</strong> Describes terrain or surfaces that are even and without slopes.</p>
                    <p class="example"><strong>Example:</strong> "The Netherlands is known for its flat landscape."</p>
                </div>
                
                <div class="vocabulary-item">
                    <h3>how far</h3>
                    <p><strong>Definition:</strong> Used to ask about the distance between two points.</p>
                    <p><strong>Usage:</strong> A question phrase inquiring about physical distance or metaphorical distance.</p>
                    <p class="example"><strong>Example:</strong> "How far is the airport from the city center?"</p>
                </div>
                
                <div class="vocabulary-item">
                    <h3>ring road</h3>
                    <p><strong>Definition:</strong> A road that circles around a town or city, designed to reduce traffic through the center.</p>
                    <p><strong>Usage:</strong> Transportation term for circular highways around urban areas.</p>
                    <p class="example"><strong>Example:</strong> "Take the ring road to avoid the city center traffic."</p>
                </div>
                
                <div class="vocabulary-item">
                    <h3>commute</h3>
                    <p><strong>Definition:</strong> To travel some distance between one's home and place of work on a regular basis.</p>
                    <p><strong>Usage:</strong> Describes regular travel to and from work or school.</p>
                    <p class="example"><strong>Example:</strong> "My daily commute to work takes about 45 minutes."</p>
                </div>
                
                <div class="vocabulary-item">
                    <h3>hopefully</h3>
                    <p><strong>Definition:</strong> In a hopeful manner; used to express what is hoped for.</p>
                    <p><strong>Usage:</strong> Adverb expressing optimism or expectation.</p>
                    <p class="example"><strong>Example:</strong> "Hopefully, it won't rain during our picnic tomorrow."</p>
                </div>
                
                <div class="vocabulary-item">
                    <h3>kindergarten</h3>
                    <p><strong>Definition:</strong> A school or class for young children, usually between the ages of four and six.</p>
                    <p><strong>Usage:</strong> Educational term for early childhood education.</p>
                    <p class="example"><strong>Example:</strong> "My daughter will start kindergarten next September."</p>
                </div>
                
                <div class="vocabulary-item">
                    <h3>bones</h3>
                    <p><strong>Definition:</strong> The hard whitish tissue making up the skeleton in humans and other vertebrates.</p>
                    <p><strong>Usage:</strong> Anatomical term for skeletal structure.</p>
                    <p class="example"><strong>Example:</strong> "The doctor said I broke two bones in my wrist."</p>
                </div>
                
                <div class="vocabulary-item">
                    <h3>mistake</h3>
                    <p><strong>Definition:</strong> An action or judgment that is misguided or wrong.</p>
                    <p><strong>Usage:</strong> Refers to errors in judgment, action, or understanding.</p>
                    <p class="example"><strong>Example:</strong> "I made a mistake in my calculations."</p>
                </div>
            </div>
        </div>

        <!-- Fill in the Gaps Section -->
        <div id="fill-gaps" class="game-section">
            <div class="word-bank">
                <h3><i class="fas fa-list-ul icon"></i> Word Bank - Choose from these words:</h3>
                <div class="word-options">
                    <span class="word-option">decrease</span>
                    <span class="word-option">thousand</span>
                    <span class="word-option">inhabitants</span>
                    <span class="word-option">flat</span>
                    <span class="word-option">how far</span>
                    <span class="word-option">ring road</span>
                    <span class="word-option">commute</span>
                    <span class="word-option">hopefully</span>
                    <span class="word-option">kindergarten</span>
                    <span class="word-option">bones</span>
                    <span class="word-option">mistake</span>
                </div>
            </div>

            <div id="fill-gaps-container">
                <!-- Sentences will be dynamically inserted here -->
            </div>

            <button class="check-btn" onclick="checkFillBlanks()">Check Answers</button>
            <button class="reset-btn" onclick="resetFillBlanks()">Reset Answers</button>
        </div>

        <!-- Matching Section -->
        <div id="matching" class="game-section">
            <h2 style="text-align: center; margin-bottom: 20px; color: #4a6fa5;">Match the words with their definitions</h2>
            <div class="matching-container">
                <div class="match-column">
                    <h4>Vocabulary Words</h4>
                    <div class="match-item" data-word="decrease" onclick="selectMatch(this)">decrease</div>
                    <div class="match-item" data-word="thousand" onclick="selectMatch(this)">thousand</div>
                    <div class="match-item" data-word="inhabitants" onclick="selectMatch(this)">inhabitants</div>
                    <div class="match-item" data-word="flat" onclick="selectMatch(this)">flat</div>
                    <div class="match-item" data-word="how far" onclick="selectMatch(this)">how far</div>
                    <div class="match-item" data-word="ring road" onclick="selectMatch(this)">ring road</div>
                    <div class="match-item" data-word="commute" onclick="selectMatch(this)">commute</div>
                    <div class="match-item" data-word="hopefully" onclick="selectMatch(this)">hopefully</div>
                    <div class="match-item" data-word="kindergarten" onclick="selectMatch(this)">kindergarten</div>
                    <div class="match-item" data-word="bones" onclick="selectMatch(this)">bones</div>
                    <div class="match-item" data-word="mistake" onclick="selectMatch(this)">mistake</div>
                </div>
                <div class="match-column">
                    <h4>Definitions</h4>
                    <div id="meanings-container">
                        <!-- Meanings will be dynamically inserted here -->
                    </div>
                </div>
            </div>
            <div class="feedback" id="matching-feedback" style="display: none;"></div>
            <button class="check-btn" onclick="checkMatching()">Check Matching</button>
            <button class="reset-btn" onclick="resetMatching()">Reset Matching</button>
        </div>

        <!-- Multiple Choice Section -->
        <div id="multiple-choice" class="game-section">
            <div class="question">
                <h3>Question 1: "Decrease" means:</h3>
                <div class="options">
                    <div class="option" onclick="selectOption(this, false)">To become larger or more</div>
                    <div class="option" onclick="selectOption(this, true)">To become smaller or less</div>
                    <div class="option" onclick="selectOption(this, false)">To stay the same</div>
                    <div class="option" onclick="selectOption(this, false)">To disappear completely</div>
                </div>
                <div class="feedback" id="mc-feedback-1" style="display: none;"></div>
            </div>

            <div class="question">
                <h3>Question 2: A "thousand" is:</h3>
                <div class="options">
                    <div class="option" onclick="selectOption(this, false)">100</div>
                    <div class="option" onclick="selectOption(this, true)">1,000</div>
                    <div class="option" onclick="selectOption(this, false)">10,000</div>
                    <div class="option" onclick="selectOption(this, false)">1,000,000</div>
                </div>
                <div class="feedback" id="mc-feedback-2" style="display: none;"></div>
            </div>

            <div class="question">
                <h3>Question 3: "Inhabitants" refers to:</h3>
                <div class="options">
                    <div class="option" onclick="selectOption(this, false)">Visitors to a place</div>
                    <div class="option" onclick="selectOption(this, true)">People or animals living in a place</div>
                    <div class="option" onclick="selectOption(this, false)">Buildings in an area</div>
                    <div class="option" onclick="selectOption(this, false)">Natural resources of a region</div>
                </div>
                <div class="feedback" id="mc-feedback-3" style="display: none;"></div>
            </div>

            <div class="question">
                <h3>Question 4: "Flat" terrain is:</h3>
                <div class="options">
                    <div class="option" onclick="selectOption(this, false)">Very mountainous</div>
                    <div class="option" onclick="selectOption(this, true)">Level without raised areas</div>
                    <div class="option" onclick="selectOption(this, false)">Extremely steep</div>
                    <div class="option" onclick="selectOption(this, false)">Full of valleys</div>
                </div>
                <div class="feedback" id="mc-feedback-4" style="display: none;"></div>
            </div>

            <div class="question">
                <h3>Question 5: "How far" is used to ask about:</h3>
                <div class="options">
                    <div class="option" onclick="selectOption(this, false)">The cost of something</div>
                    <div class="option" onclick="selectOption(this, true)">Distance between points</div>
                    <div class="option" onclick="selectOption(this, false)">The weight of something</div>
                    <div class="option" onclick="selectOption(this, false)">The time something takes</div>
                </div>
                <div class="feedback" id="mc-feedback-5" style="display: none;"></div>
            </div>

            <div class="question">
                <h3>Question 6: A "ring road" is:</h3>
                <div class="options">
                    <div class="option" onclick="selectOption(this, false)">A straight highway</div>
                    <div class="option" onclick="selectOption(this, true)">A road that circles around a city</div>
                    <div class="option" onclick="selectOption(this, false)">A narrow country lane</div>
                    <div class="option" onclick="selectOption(this, false)">A pedestrian walkway</div>
                </div>
                <div class="feedback" id="mc-feedback-6" style="display: none;"></div>
            </div>
            
            <div class="question">
                <h3>Question 7: To "commute" means to:</h3>
                <div class="options">
                    <div class="option" onclick="selectOption(this, false)">Work from home</div>
                    <div class="option" onclick="selectOption(this, true)">Travel regularly to work</div>
                    <div class="option" onclick="selectOption(this, false)">Take a vacation</div>
                    <div class="option" onclick="selectOption(this, false)">Move to a new city</div>
                </div>
                <div class="feedback" id="mc-feedback-7" style="display: none;"></div>
            </div>
            
            <div class="question">
                <h3>Question 8: "Hopefully" expresses:</h3>
                <div class="options">
                    <div class="option" onclick="selectOption(this, false)">Certainty</div>
                    <div class="option" onclick="selectOption(this, true)">Optimism or expectation</div>
                    <div class="option" onclick="selectOption(this, false)">Disappointment</div>
                    <div class="option" onclick="selectOption(this, false)">Anger</div>
                </div>
                <div class="feedback" id="mc-feedback-8" style="display: none;"></div>
            </div>
            
            <div class="question">
                <h3>Question 9: "Kindergarten" is:</h3>
                <div class="options">
                    <div class="option" onclick="selectOption(this, false)">A high school</div>
                    <div class="option" onclick="selectOption(this, true)">A school for young children</div>
                    <div class="option" onclick="selectOption(this, false)">A university</div>
                    <div class="option" onclick="selectOption(this, false)">A vocational school</div>
                </div>
                <div class="feedback" id="mc-feedback-9" style="display: none;"></div>
            </div>
            
            <div class="question">
                <h3>Question 10: "Bones" are:</h3>
                <div class="options">
                    <div class="option" onclick="selectOption(this, false)">Muscles in the body</div>
                    <div class="option" onclick="selectOption(this, true)">Hard tissue making up the skeleton</div>
                    <div class="option" onclick="selectOption(this, false)">Organs like the heart and lungs</div>
                    <div class="option" onclick="selectOption(this, false)">Blood vessels</div>
                </div>
                <div class="feedback" id="mc-feedback-10" style="display: none;"></div>
            </div>
            
            <div class="question">
                <h3>Question 11: A "mistake" is:</h3>
                <div class="options">
                    <div class="option" onclick="selectOption(this, false)">A correct decision</div>
                    <div class="option" onclick="selectOption(this, true)">An error in judgment or action</div>
                    <div class="option" onclick="selectOption(this, false)">A perfect solution</div>
                    <div class="option" onclick="selectOption(this, false)">An intentional action</div>
                </div>
                <div class="feedback" id="mc-feedback-11" style="display: none;"></div>
            </div>
            
            <button class="reset-btn" onclick="resetMultipleChoice()">Reset Answers</button>
        </div>
    </div>

    <script>
        let score = 0;
        let selectedWord = null;
        let selectedMeaning = null;
        let matchedPairs = [];
        
        // Track correct answers for each section
        let fillBlanksCorrect = 0;
        let matchingCorrect = 0;
        let multipleChoiceCorrect = 0;
        
        // Definitions for the matching game
        const definitions = [
            { meaning: "decrease", text: "To become smaller or less in size or amount" },
            { meaning: "thousand", text: "The number 1,000" },
            { meaning: "inhabitants", text: "People or animals living in a particular place" },
            { meaning: "flat", text: "Having a level surface without slopes" },
            { meaning: "how far", text: "A question asking about distance" },
            { meaning: "ring road", text: "A road that circles around a city" },
            { meaning: "commute", text: "To travel regularly to work" },
            { meaning: "hopefully", text: "Expressing optimism or expectation" },
            { meaning: "kindergarten", text: "A school for young children" },
            { meaning: "bones", text: "Hard tissue making up the skeleton" },
            { meaning: "mistake", text: "An error in judgment or action" }
        ];

        // Sentences for the fill-in-the-blanks game
        const sentences = [
            { text: "The company plans to <input type='text' class='fill-blank' data-answer='decrease' placeholder='answer'> its carbon emissions by 20% next year.", answer: "decrease" },
            { text: "Over a <input type='text' class='fill-blank' data-answer='thousand' placeholder='answer'> people attended the concert last night.", answer: "thousand" },
            { text: "The island's <input type='text' class='fill-blank' data-answer='inhabitants' placeholder='answer'> have a unique culture and traditions.", answer: "inhabitants" },
            { text: "The Netherlands is known for its <input type='text' class='fill-blank' data-answer='flat' placeholder='answer'> landscape.", answer: "flat" },
            { text: "<input type='text' class='fill-blank' data-answer='How far' placeholder='answer'> is the airport from the city center?", answer: "How far" },
            { text: "Take the <input type='text' class='fill-blank' data-answer='ring road' placeholder='answer'> to avoid the city center traffic.", answer: "ring road" },
            { text: "My daily <input type='text' class='fill-blank' data-answer='commute' placeholder='answer'> to work takes about 45 minutes.", answer: "commute" },
            { text: "<input type='text' class='fill-blank' data-answer='Hopefully' placeholder='answer'>, it won't rain during our picnic tomorrow.", answer: "Hopefully" },
            { text: "My daughter will start <input type='text' class='fill-blank' data-answer='kindergarten' placeholder='answer'> next September.", answer: "kindergarten" },
            { text: "The doctor said I broke two <input type='text' class='fill-blank' data-answer='bones' placeholder='answer'> in my wrist.", answer: "bones" },
            { text: "I made a <input type='text' class='fill-blank' data-answer='mistake' placeholder='answer'> in my calculations.", answer: "mistake" },
            { text: "We need to <input type='text' class='fill-blank' data-answer='decrease' placeholder='answer'> our expenses to save money.", answer: "decrease" },
            { text: "The ancient city had over ten <input type='text' class='fill-blank' data-answer='thousand' placeholder='answer'> inhabitants at its peak.", answer: "thousand" },
            { text: "The local <input type='text' class='fill-blank' data-answer='inhabitants' placeholder='answer'> were very friendly to tourists.", answer: "inhabitants" },
            { text: "The road was perfectly <input type='text' class='fill-blank' data-answer='flat' placeholder='answer'>, making for an easy bike ride.", answer: "flat" },
            { text: "<input type='text' class='fill-blank' data-answer='How far' placeholder='answer'> have you run in your training?", answer: "How far" },
            { text: "The new <input type='text' class='fill-blank' data-answer='ring road' placeholder='answer'> has significantly reduced traffic congestion.", answer: "ring road" },
            { text: "Her <input type='text' class='fill-blank' data-answer='commute' placeholder='answer'> involves taking both a train and a bus.", answer: "commute" },
            { text: "<input type='text' class='fill-blank' data-answer='Hopefully' placeholder='answer'>, we'll finish the project on time.", answer: "Hopefully" },
            { text: "The <input type='text' class='fill-blank' data-answer='kindergarten' placeholder='answer'> teacher read a story to the children.", answer: "kindergarten" },
            { text: "Archaeologists discovered ancient <input type='text' class='fill-blank' data-answer='bones' placeholder='answer'> at the dig site.", answer: "bones" },
            { text: "It was a <input type='text' class='fill-blank' data-answer='mistake' placeholder='answer'> to leave without saying goodbye.", answer: "mistake" }
        ];

        // Function to shuffle array (Fisher-Yates algorithm)
        function shuffleArray(array) {
            for (let i = array.length - 1; i > 0; i--) {
                const j = Math.floor(Math.random() * (i + 1));
                [array[i], array[j]] = [array[j], array[i]];
            }
            return array;
        }

        // Initialize the fill-in-the-blanks game with shuffled sentences
        function initFillBlanks() {
            const container = document.getElementById('fill-gaps-container');
            container.innerHTML = '';
            
            // Shuffle the sentences
            const shuffledSentences = shuffleArray([...sentences]);
            
            // Create and append the sentence elements
            shuffledSentences.forEach((sentence, index) => {
                const div = document.createElement('div');
                div.className = 'question';
                div.innerHTML = `
                    <h3>Question ${index + 1}:</h3>
                    <p>${sentence.text}</p>
                    <div class="feedback" id="feedback-${index + 1}" style="display: none;"></div>
                `;
                container.appendChild(div);
            });
        }

        // Initialize the matching game with shuffled definitions
        function initMatchingGame() {
            const meaningsContainer = document.getElementById('meanings-container');
            meaningsContainer.innerHTML = '';
            
            // Shuffle the definitions
            const shuffledDefinitions = shuffleArray([...definitions]);
            
            // Create and append the definition elements
            shuffledDefinitions.forEach(def => {
                const div = document.createElement('div');
                div.className = 'match-item';
                div.setAttribute('data-meaning', def.meaning);
                div.onclick = function() { selectMatch(this); };
                div.textContent = def.text;
                meaningsContainer.appendChild(div);
            });
        }

        function showSection(sectionId) {
            // Hide all sections
            document.querySelectorAll('.game-section').forEach(section => {
                section.classList.remove('active');
            });
            
            // Remove active class from all buttons
            document.querySelectorAll('.nav-btn').forEach(btn => {
                btn.classList.remove('active');
            });
            
            // Show selected section
            document.getElementById(sectionId).classList.add('active');
            
            // Add active class to clicked button
            event.target.classList.add('active');
            
            // If showing fill-in-the-blanks section, reinitialize with shuffled sentences
            if (sectionId === 'fill-gaps') {
                initFillBlanks();
            }
            
            // If showing matching section, reinitialize with shuffled definitions
            if (sectionId === 'matching') {
                initMatchingGame();
                // Reset matching game state
                document.querySelectorAll('.match-item').forEach(item => {
                    item.classList.remove('selected', 'matched');
                });
                selectedWord = null;
                selectedMeaning = null;
                matchedPairs = [];
                document.getElementById('matching-feedback').style.display = 'none';
            }
            
            // Update score display
            updateScore();
        }

        function checkFillBlanks() {
            const blanks = document.querySelectorAll('.fill-blank');
            let correctCount = 0;
            
            blanks.forEach((blank, index) => {
                const userAnswer = blank.value.toLowerCase().trim();
                const correctAnswer = blank.dataset.answer.toLowerCase();
                
                if (userAnswer === correctAnswer) {
                    blank.classList.remove('incorrect');
                    blank.classList.add('correct');
                    correctCount++;
                } else {
                    blank.classList.remove('correct');
                    blank.classList.add('incorrect');
                }
                
                // Show feedback for each question
                const feedback = document.getElementById(`feedback-${index+1}`);
                if (userAnswer === correctAnswer) {
                    feedback.textContent = '✅ Correct!';
                    feedback.className = 'feedback correct';
                } else {
                    feedback.textContent = `❌ Incorrect. The correct answer is: "${blank.dataset.answer}"`;
                    feedback.className = 'feedback incorrect';
                }
                feedback.style.display = 'block';
            });
            
            fillBlanksCorrect = correctCount;
            updateScore();
        }

        function resetFillBlanks() {
            const blanks = document.querySelectorAll('.fill-blank');
            blanks.forEach(blank => {
                blank.value = '';
                blank.classList.remove('correct', 'incorrect');
            });
            
            const feedbacks = document.querySelectorAll('#fill-gaps .feedback');
            feedbacks.forEach(feedback => {
                feedback.style.display = 'none';
            });
            
            fillBlanksCorrect = 0;
            updateScore();
        }

        function selectMatch(element) {
            if (element.classList.contains('matched')) return;
            
            if (element.dataset.word) {
                // Word selected
                if (selectedWord) selectedWord.classList.remove('selected');
                selectedWord = element;
                element.classList.add('selected');
            } else {
                // Meaning selected
                if (selectedMeaning) selectedMeaning.classList.remove('selected');
                selectedMeaning = element;
                element.classList.add('selected');
            }
            
            // Check if we have both word and meaning selected
            if (selectedWord && selectedMeaning) {
                checkMatch();
            }
        }

        function checkMatch() {
            const feedback = document.getElementById('matching-feedback');
            
            if (selectedWord.dataset.word === selectedMeaning.dataset.meaning) {
                // Correct match
                selectedWord.classList.remove('selected');
                selectedWord.classList.add('matched');
                selectedMeaning.classList.remove('selected');
                selectedMeaning.classList.add('matched');
                
                matchedPairs.push(selectedWord.dataset.word);
                
                feedback.textContent = '✅ Correct match!';
                feedback.className = 'feedback correct';
                
                // Check if all matches are complete
                if (matchedPairs.length === definitions.length) {
                    feedback.textContent = '🎉 Congratulations! You matched all terms correctly!';
                }
            } else {
                // Incorrect match
                feedback.textContent = '❌ Incorrect match. Try again.';
                feedback.className = 'feedback incorrect';
            }
            
            feedback.style.display = 'block';
            selectedWord = null;
            selectedMeaning = null;
            
            matchingCorrect = matchedPairs.length;
            updateScore();
        }

        function checkMatching() {
            const allMatches = document.querySelectorAll('.match-item[data-word]');
            let allCorrect = true;
            
            allMatches.forEach(item => {
                if (!item.classList.contains('matched')) {
                    allCorrect = false;
                }
            });
            
            const feedback = document.getElementById('matching-feedback');
            if (allCorrect) {
                feedback.textContent = '🎉 Excellent! All matches are correct!';
                feedback.className = 'feedback correct';
            } else {
                const unmatchedCount = definitions.length - matchedPairs.length;
                feedback.textContent = `You have ${unmatchedCount} unmatched pair${unmatchedCount !== 1 ? 's' : ''}. Keep trying!`;
                feedback.className = 'feedback incorrect';
            }
            feedback.style.display = 'block';
        }

        function resetMatching() {
            document.querySelectorAll('.match-item').forEach(item => {
                item.classList.remove('selected', 'matched');
            });
            
            initMatchingGame();
            
            selectedWord = null;
            selectedMeaning = null;
            matchedPairs = [];
            
            document.getElementById('matching-feedback').style.display = 'none';
            
            matchingCorrect = 0;
            updateScore();
        }

        function selectOption(element, isCorrect) {
            // Remove selection from all options in this question
            const options = element.parentElement.querySelectorAll('.option');
            options.forEach(opt => {
                opt.classList.remove('selected');
                opt.classList.remove('correct');
                opt.classList.remove('incorrect');
            });
            
            // Mark the selected option
            element.classList.add('selected');
            
            const questionNumber = element.closest('.question').querySelector('h3').textContent.match(/\d+/)[0];
            const feedback = document.getElementById(`mc-feedback-${questionNumber}`);
            
            if (isCorrect) {
                element.classList.add('correct');
                feedback.textContent = '✅ Correct!';
                feedback.className = 'feedback correct';
            } else {
                element.classList.add('incorrect');
                feedback.textContent = '❌ Incorrect. Try again.';
                feedback.className = 'feedback incorrect';
                
                // Show the correct answer
                options.forEach(opt => {
                    if (opt.onclick.toString().includes('true')) {
                        opt.classList.add('correct');
                    }
                });
            }
            
            feedback.style.display = 'block';
            
            // Count correct answers in multiple choice
            multipleChoiceCorrect = document.querySelectorAll('#multiple-choice .option.correct.selected').length;
            updateScore();
        }

        function resetMultipleChoice() {
            document.querySelectorAll('#multiple-choice .option').forEach(option => {
                option.classList.remove('selected', 'correct', 'incorrect');
            });
            
            document.querySelectorAll('#multiple-choice .feedback').forEach(feedback => {
                feedback.style.display = 'none';
            });
            
            multipleChoiceCorrect = 0;
            updateScore();
        }

        function updateScore() {
            // Total score
            score = fillBlanksCorrect + matchingCorrect + multipleChoiceCorrect;
            document.getElementById('score').textContent = score;
        }
        
        // Initialize the page
        window.onload = function() {
            initFillBlanks();
            initMatchingGame();
        }
    </script>
</body>
</html>

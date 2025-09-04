# Health-calculator-<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Health Calculator</title>
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;600;700&display=swap" rel="stylesheet">
    <script src="https://cdn.tailwindcss.com"></script>
    <style>
        body {
            font-family: 'Inter', sans-serif;
            background-color: #1a202c;
        }
        .container {
            max-width: 600px;
        }
        .card {
            background-color: #2d3748;
            color: #e2e8f0;
        }
        .input-group input, .input-group select {
            background-color: #4a5568;
            border: 1px solid #4a5568;
            color: #e2e8f0;
        }
        .input-group input:focus, .input-group select:focus {
            outline: none;
            box-shadow: 0 0 0 3px rgba(66, 153, 225, 0.5);
        }
    </style>
</head>
<body class="flex items-center justify-center min-h-screen p-4 sm:p-6">

    <!-- Main Container -->
    <div class="container mx-auto p-6 rounded-2xl shadow-2xl card">
        <h1 class="text-3xl sm:text-4xl font-bold text-center mb-6">Health Calculator</h1>

        <!-- Custom Message Box -->
        <div id="message-box" class="hidden bg-red-500 text-white p-3 rounded-lg mb-4 text-center"></div>

        <!-- Calculator Form -->
        <form id="health-form" class="space-y-6">
            <div class="input-group">
                <label for="age" class="block text-sm font-medium mb-1">Age (years)</label>
                <input type="number" id="age" name="age" placeholder="Enter age" class="w-full rounded-lg px-4 py-2" required>
            </div>

            <div class="input-group">
                <label class="block text-sm font-medium mb-1">Gender</label>
                <div class="flex space-x-4">
                    <label class="flex items-center">
                        <input type="radio" name="gender" value="male" class="form-radio text-indigo-600 rounded-full" required>
                        <span class="ml-2">Male</span>
                    </label>
                    <label class="flex items-center">
                        <input type="radio" name="gender" value="female" class="form-radio text-indigo-600 rounded-full" required>
                        <span class="ml-2">Female</span>
                    </label>
                </div>
            </div>

            <div class="input-group">
                <label for="height-ft" class="block text-sm font-medium mb-1">Height</label>
                <div class="flex space-x-4">
                    <input type="number" id="height-ft" name="height-ft" placeholder="Feet" class="w-1/2 rounded-lg px-4 py-2" required>
                    <input type="number" id="height-in" name="height-in" placeholder="Inches" class="w-1/2 rounded-lg px-4 py-2" required>
                </div>
            </div>

            <div class="input-group">
                <label for="weight" class="block text-sm font-medium mb-1">Weight (lbs)</label>
                <input type="number" id="weight" name="weight" placeholder="Enter weight" class="w-full rounded-lg px-4 py-2" required>
            </div>

            <div class="input-group">
                <label for="activity" class="block text-sm font-medium mb-1">Activity Level</label>
                <select id="activity" name="activity" class="w-full rounded-lg px-4 py-2">
                    <option value="1.2">Sedentary (little to no exercise)</option>
                    <option value="1.375">Lightly Active (light exercise/sports 1-3 days/week)</option>
                    <option value="1.55">Moderately Active (moderate exercise/sports 3-5 days/week)</option>
                    <option value="1.725">Very Active (hard exercise/sports 6-7 days a week)</option>
                    <option value="1.9">Extra Active (very hard exercise & a physical job)</option>
                </select>
            </div>
            
            <button type="submit" class="w-full bg-indigo-600 hover:bg-indigo-700 text-white font-bold py-3 px-6 rounded-lg transition-colors duration-300">
                Calculate Health
            </button>
        </form>

        <!-- Results Display -->
        <div id="results-section" class="mt-8 space-y-4 hidden">
            <h2 class="text-2xl font-bold text-center mb-4">Your Results</h2>
            <div id="bmi-result" class="bg-gray-700 p-4 rounded-lg flex flex-col sm:flex-row justify-between items-center text-center sm:text-left">
                <span class="font-medium text-lg">BMI:</span>
                <span id="bmi-value" class="text-xl font-bold"></span>
                <span id="bmi-category" class="text-sm"></span>
            </div>

            <div id="bmr-result" class="bg-gray-700 p-4 rounded-lg flex flex-col sm:flex-row justify-between items-center text-center sm:text-left">
                <span class="font-medium text-lg">BMR (Basal Metabolic Rate):</span>
                <span id="bmr-value" class="text-xl font-bold"></span>
            </div>

            <div id="calorie-result" class="bg-gray-700 p-4 rounded-lg flex flex-col sm:flex-row justify-between items-center text-center sm:text-left">
                <span class="font-medium text-lg">Recommended Daily Calories:</span>
                <span id="calorie-value" class="text-xl font-bold"></span>
            </div>
        </div>

    </div>

    <script>
        document.addEventListener('DOMContentLoaded', () => {
            const form = document.getElementById('health-form');
            const messageBox = document.getElementById('message-box');
            const resultsSection = document.getElementById('results-section');
            const bmiValueSpan = document.getElementById('bmi-value');
            const bmiCategorySpan = document.getElementById('bmi-category');
            const bmrValueSpan = document.getElementById('bmr-value');
            const calorieValueSpan = document.getElementById('calorie-value');

            // Function to display a message in the custom box
            function showMessage(message) {
                messageBox.textContent = message;
                messageBox.classList.remove('hidden');
                resultsSection.classList.add('hidden');
            }

            // Function to hide the message box
            function hideMessage() {
                messageBox.classList.add('hidden');
            }

            form.addEventListener('submit', (e) => {
                e.preventDefault();
                hideMessage();

                // Get form values
                const age = parseFloat(document.getElementById('age').value);
                const gender = document.querySelector('input[name="gender"]:checked')?.value;
                const heightFt = parseFloat(document.getElementById('height-ft').value);
                const heightIn = parseFloat(document.getElementById('height-in').value);
                const weightLbs = parseFloat(document.getElementById('weight').value);
                const activityFactor = parseFloat(document.getElementById('activity').value);

                // Validation
                if (!age || !gender || !heightFt || !heightIn || !weightLbs || age <= 0 || heightFt < 0 || heightIn < 0 || weightLbs <= 0) {
                    showMessage("Please fill out all fields with valid, positive numbers.");
                    return;
                }

                // Convert to metric for calculations
                const heightInches = (heightFt * 12) + heightIn;
                const heightCm = heightInches * 2.54;
                const weightKg = weightLbs * 0.453592;
                const heightM = heightCm / 100;

                // 1. BMI Calculation
                const bmi = weightKg / (heightM * heightM);
                
                let bmiCategory = '';
                if (bmi < 18.5) {
                    bmiCategory = 'Underweight';
                } else if (bmi >= 18.5 && bmi < 24.9) {
                    bmiCategory = 'Normal Weight';
                } else if (bmi >= 25 && bmi < 29.9) {
                    bmiCategory = 'Overweight';
                } else {
                    bmiCategory = 'Obesity';
                }
                
                // 2. BMR (Basal Metabolic Rate) Calculation (Mifflin-St Jeor Equation)
                let bmr = 0;
                if (gender === 'male') {
                    bmr = (10 * weightKg) + (6.25 * heightCm) - (5 * age) + 5;
                } else { // female
                    bmr = (10 * weightKg) + (6.25 * heightCm) - (5 * age) - 161;
                }

                // 3. Recommended Daily Calories
                const recommendedCalories = bmr * activityFactor;

                // Update UI with results
                bmiValueSpan.textContent = bmi.toFixed(2);
                bmiCategorySpan.textContent = `(${bmiCategory})`;
                bmrValueSpan.textContent = Math.round(bmr);
                calorieValueSpan.textContent = Math.round(recommendedCalories);
                
                // Show the results section
                resultsSection.classList.remove('hidden');
            });
        });
    </script>
</body>
</html>


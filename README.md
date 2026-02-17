# 🥗 Health-Based Recipe Recommendation System

## 🧾 Project Overview

This Health-Based Recipe Recommendation System is a Flask web application that provides personalized recipe suggestions based on a user's health profile and available ingredients. The system considers factors such as age, gender, height, weight, activity level, and health goals (weight loss, gain, or maintenance) to calculate BMI, BMR, and calorie requirements.

Recipes are recommended using a Breadth-First Search (BFS) algorithm applied on a graph of recipes connected through shared ingredients. Nutritional constraints such as calories, fats, carbohydrates, and protein are applied to ensure healthy and relevant recommendations.

## ✨ Key Features

- User health input form (age, gender, height, weight, activity level)
- Automatic BMI and BMR calculation
- Meal-level calorie recommendation based on health goals
- Ingredient-based recipe selection
- Graph-based recipe traversal using BFS algorithm
- Nutritional filtering (calories, fat, carbs, protein)
- Ranked recommendations based on ingredient match score
- Clean and user-friendly web interface

## 🧠 How It Works

1. User enters health details and selects available ingredients.
2. BMI and BMR are calculated to estimate daily calorie requirements.
3. Recipes are represented as graph nodes connected by shared ingredients.
4. BFS is used to traverse related recipes efficiently.
5. Recipes are filtered based on calorie and nutrition limits.
6. Final recommendations are ranked based on ingredient overlap.
7. The best matching recipe is displayed with ingredients and instructions.

## 🛠️ Technologies Used

- Python
- Flask
- Pandas
- HTML & CSS
- CSV Datasets
- BFS Algorithm
- Graph-based Data Traversal

## 📌 Author
Ritu Valand

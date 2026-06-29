# Fitness Goals - Macro Calculator

A web application that helps users track their fitness goals and calculate daily calorie and macronutrient targets based on their personal metrics and fitness objectives.

## Features

✅ **User Profile Management**
- Input personal metrics (age, gender, weight, height, activity level)
- Select fitness goal (Lose Weight, Maintain, Gain Muscle)

✅ **Macro Calculator**
- Calculates BMR (Basal Metabolic Rate) using Mifflin-St Jeor formula
- Calculates TDEE (Total Daily Energy Expenditure)
- Provides personalized daily calorie target
- Breaks down daily macronutrients (Protein, Carbs, Fats)
- Adjusts macros based on fitness goal

✅ **Profile Storage**
- Save multiple profiles to browser LocalStorage
- View all saved profiles
- Delete profiles as needed

✅ **Responsive Design**
- Mobile-friendly interface
- Works on all devices and screen sizes

## Project Structure

```
fitness-goals/
├── index.html              # Main HTML file
├── server.js               # Express server
├── package.json            # Project dependencies
├── README.md               # This file
├── .gitignore              # Git ignore rules
└── src/
    ├── css/
    │   └── style.css       # Styling
    └── js/
        ├── calculator.js   # Macro calculation logic
        └── profile.js      # UI and profile management
```

## Installation & Setup

### Prerequisites
- Node.js (v14 or higher)
- npm (comes with Node.js)

### Steps to Run Locally

1. **Clone the repository**
   ```bash
   git clone https://github.com/Min-hao11/fitness-goals.git
   cd fitness-goals
   ```

2. **Install dependencies**
   ```bash
   npm install
   ```

3. **Start the server**
   ```bash
   npm start
   ```

4. **Open in browser**
   - Navigate to `http://localhost:3000`
   - The app will load in your browser

## How to Use

1. **Enter Your Profile Information**
   - Age, Gender, Weight (kg), Height (cm)
   - Activity Level (from sedentary to very active)
   - Select your primary fitness goal

2. **Calculate Your Macros**
   - Click "Calculate My Macros" button
   - Your daily calorie target and macro breakdown will appear

3. **Save Your Profile**
   - Click "Save to Profile" to store your profile
   - Your profile is saved to browser LocalStorage
   - View all saved profiles below

4. **Track Multiple Profiles**
   - Calculate and save different profiles for different goals
   - Compare your targets across profiles
   - Delete profiles you no longer need

## Calculations

### BMR (Basal Metabolic Rate)
Using the Mifflin-St Jeor formula:
- **Men:** (10 × weight) + (6.25 × height) - (5 × age) + 5
- **Women:** (10 × weight) + (6.25 × height) - (5 × age) - 161

### TDEE (Total Daily Energy Expenditure)
TDEE = BMR × Activity Multiplier

**Activity Multipliers:**
- Sedentary: 1.2
- Light: 1.375
- Moderate: 1.55
- Active: 1.725
- Very Active: 1.9

### Calorie Adjustments by Goal
- **Lose Weight:** -500 kcal/day (~0.5 kg/week deficit)
- **Maintain:** No adjustment
- **Gain Muscle:** +300 kcal/day (surplus for muscle building)

### Macro Ratios by Goal
**Lose Weight:**
- Protein: 35%
- Carbs: 40%
- Fats: 25%

**Maintain:**
- Protein: 30%
- Carbs: 45%
- Fats: 25%

**Gain Muscle:**
- Protein: 30%
- Carbs: 45%
- Fats: 25%

## Technologies Used

- **Frontend:** HTML5, CSS3, JavaScript (Vanilla)
- **Backend:** Node.js, Express.js
- **Storage:** Browser LocalStorage
- **Design:** Responsive, Modern UI with Gradient backgrounds

## Future Enhancements

- [ ] Backend database integration (MongoDB/Firebase)
- [ ] User authentication system
- [ ] Profile persistence across devices
- [ ] Meal planning suggestions
- [ ] Progress tracking and history
- [ ] Export profiles to PDF
- [ ] Mobile app (React Native/Flutter)
- [ ] Integration with fitness trackers

## Browser Compatibility

- Chrome (latest)
- Firefox (latest)
- Safari (latest)
- Edge (latest)
- Mobile browsers (iOS Safari, Chrome Mobile)

## Contributing

Feel free to fork this project and submit pull requests for any improvements.

## License

This project is open source and available under the MIT License.

## Support

For issues or questions, please open an issue on GitHub.

---

**Happy tracking! 💪**

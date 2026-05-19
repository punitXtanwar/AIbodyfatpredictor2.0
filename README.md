# AI Body Fat Predictor

A stunning, futuristic AI-powered web application that predicts body fat percentage using advanced machine learning. Built with React, Tailwind CSS, and Framer Motion, featuring a real Random Forest model running entirely in the browser.

![AI Body Fat Predictor](https://img.shields.io/badge/React-18-blue)
![Tailwind CSS](https://img.shields.io/badge/Tailwind-3-cyan)
![Framer Motion](https://img.shields.io/badge/Framer%20Motion-10-purple)
![Scikit-learn](https://img.shields.io/badge/Scikit--learn-1.3-orange)

## Live Demo

Visit the live site: [https://yourusername.github.io/ai-bodyfat-predictor](https://yourusername.github.io/ai-bodyfat-predictor)

## Features

- **Real ML Prediction**: Uses an actual trained Random Forest model with 50 decision trees
- **Instant Analysis**: All predictions run locally in your browser - no server needed
- **Beautiful UI**: Dark futuristic theme with glassmorphism, neon glows, and smooth animations
- **Comprehensive Results**: Body fat %, BMI, fitness score, health category, and AI confidence
- **Personalized Recommendations**: AI-generated fitness, cardio, and nutrition advice
- **Responsive Design**: Works perfectly on desktop, tablet, and mobile devices
- **Particle Background**: Animated canvas-based particle network
- **Scroll Animations**: Framer Motion-powered reveal animations

## Tech Stack

| Technology | Purpose |
|------------|---------|
| React 18 | UI Framework |
| Tailwind CSS | Styling |
| Framer Motion | Animations |
| Font Awesome | Icons |
| Google Fonts | Typography (Poppins, Inter) |
| Scikit-learn | Model Training (Python) |
| GitHub Pages | Hosting |

## Dataset

The model is trained on the **Body Fat Dataset** containing 252 real body composition measurements:

- **Samples**: 252 individuals (ages 22-81)
- **Features**: 12 body measurements
- **Target**: Body fat percentage

### Features Used:
1. Age (years)
2. Weight (lbs)
3. Height (inches)
4. Neck circumference (cm)
5. Chest circumference (cm)
6. Abdomen circumference (cm)
7. Hip circumference (cm)
8. Thigh circumference (cm)
9. Knee circumference (cm)
10. Biceps circumference (cm)
11. Forearm circumference (cm)
12. Wrist circumference (cm)

## Model Performance

| Metric | Value |
|--------|-------|
| Algorithm | Random Forest Regressor |
| Estimators | 50 decision trees |
| Max Depth | 12 |
| R² Score | 0.67 |
| Mean Absolute Error | 3.3% |
| Most Important Feature | Abdomen circumference |

## How It Works

1. **Data Collection**: Users input 12 body measurements
2. **Feature Processing**: Values are passed directly to the model
3. **ML Prediction**: The embedded Random Forest model processes the input
4. **Result Display**: Body fat % is shown with health category and confidence
5. **Health Analysis**: BMI, fitness score, and recommendations are generated

## Project Structure

```
ai-bodyfat-predictor/
├── index.html          # Main application file (single-file React app)
├── README.md           # This file
└── .github/
    └── workflows/
        └── deploy.yml  # GitHub Actions deployment config
```

## How to Deploy on GitHub Pages

### Step 1: Create a New Repository
1. Go to [GitHub](https://github.com) and create a new repository
2. Name it `ai-bodyfat-predictor` (or any name you prefer)
3. Make it public

### Step 2: Upload the Files
1. Clone the repository locally:
   ```bash
   git clone https://github.com/YOUR_USERNAME/ai-bodyfat-predictor.git
   cd ai-bodyfat-predictor
   ```

2. Copy the `index.html` file into the repository folder

3. Commit and push:
   ```bash
   git add index.html
   git commit -m "Initial commit: AI Body Fat Predictor"
   git push origin main
   ```

### Step 3: Enable GitHub Pages
1. Go to your repository on GitHub
2. Click **Settings** → **Pages**
3. Under "Source", select **Deploy from a branch**
4. Select **main** branch and **/(root)** folder
5. Click **Save**
6. Wait 1-2 minutes for the site to deploy
7. Your site will be live at: `https://YOUR_USERNAME.github.io/ai-bodyfat-predictor`

### Alternative: GitHub Actions Deployment

Create `.github/workflows/deploy.yml`:

```yaml
name: Deploy to GitHub Pages

on:
  push:
    branches: [ main ]

permissions:
  contents: read
  pages: write
  id-token: write

concurrency:
  group: "pages"
  cancel-in-progress: false

jobs:
  deploy:
    environment:
      name: github-pages
      url: ${{ steps.deployment.outputs.page_url }}
    runs-on: ubuntu-latest
    steps:
      - name: Checkout
        uses: actions/checkout@v4
      - name: Setup Pages
        uses: actions/configure-pages@v4
      - name: Upload artifact
        uses: actions/upload-pages-artifact@v3
        with:
          path: '.'
      - name: Deploy to GitHub Pages
        id: deployment
        uses: actions/deploy-pages@v4
```

## Customization

### Changing Colors
Edit the Tailwind config in the `<script>` tag at the top of `index.html`:

```javascript
tailwind.config = {
    theme: {
        extend: {
            colors: {
                'neon-blue': '#00D4FF',
                'neon-purple': '#8B5CF6',
                'neon-cyan': '#22D3EE',
                'dark-bg': '#0B0F1A',
            }
        }
    }
}
```

### Adding Team Members
Edit the `TeamSection` component in `index.html`:

```javascript
const team = [
    {
        name: 'Your Name',
        role: 'ML Engineer',
        desc: 'Your description here',
        github: 'https://github.com/yourusername',
        linkedin: 'https://linkedin.com/in/yourusername'
    }
];
```

### Updating Model
To retrain the model with new data:

1. Prepare your dataset in CSV format with the same columns
2. Run the training script (see `train_model.py` below)
3. Replace the `rfModel` constant in `index.html`

## Model Training Script

```python
import pandas as pd
from sklearn.ensemble import RandomForestRegressor
from sklearn.model_selection import train_test_split
import json

# Load data
df = pd.read_csv('bodyfat.csv')

# Features (no density - users can't measure it)
features = ['Age', 'Weight', 'Height', 'Neck', 'Chest', 
            'Abdomen', 'Hip', 'Thigh', 'Knee', 
            'Biceps', 'Forearm', 'Wrist']
X = df[features]
y = df['BodyFat']

# Train
X_train, X_test, y_train, y_test = train_test_split(X, y, test_size=0.2, random_state=42)
rf = RandomForestRegressor(n_estimators=50, max_depth=12, random_state=42)
rf.fit(X_train, y_train)

# Export model for JavaScript
model_data = {
    'n_features': len(features),
    'feature_names': features,
    'n_estimators': len(rf.estimators_),
    'trees': []
}

for tree in rf.estimators_:
    tree_model = tree.tree_
    model_data['trees'].append({
        'node_count': tree_model.node_count,
        'children_left': tree_model.children_left.tolist(),
        'children_right': tree_model.children_right.tolist(),
        'feature': tree_model.feature.tolist(),
        'threshold': tree_model.threshold.tolist(),
        'value': tree_model.value[:, 0, 0].tolist(),
    })

# Save
with open('rf_model.json', 'w') as f:
    json.dump(model_data, f)
```

## Browser Compatibility

- Chrome 80+
- Firefox 75+
- Safari 13+
- Edge 80+

## Performance

- **First Load**: ~2 seconds (model initialization)
- **Prediction**: <100ms (runs locally)
- **Bundle Size**: ~440KB (includes embedded ML model)
- **No External API Calls**: Everything runs in the browser

## License

MIT License - feel free to use for your college projects!

## Credits

- Dataset: Body Fat Dataset (252 samples)
- Icons: Font Awesome 6
- Fonts: Google Fonts (Poppins, Inter)
- UI Inspiration: Modern SaaS dashboards, Glassmorphism design

---

**Built with passion for AI, fitness, and beautiful design.**

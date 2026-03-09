# FinTweet - Stock Prediction and Sentiment Analysis

FinTweet is a full-stack application designed to provide real-time stock data, sentiment analysis from tweets, and stock price predictions. The project is composed of three main parts: a Node.js backend, a React.js frontend, and a Flask-based machine learning service.

## Project Overview

FinTweet aims to help users make informed decisions by combining traditional stock market data with social sentiment. It features a dashboard similar to TradingView, allowing users to view stock prices, sentiment graphs, and a stream of relevant tweets.

## Architecture

The FinTweet application follows a microservices-like architecture, separating concerns into three main components:

*   **FinTweet Backend (Node.js/Express)**: Acts as the central API gateway, handling requests from the frontend, managing user authentication, and orchestrating data retrieval from external sources and the Flask ML service. It uses MongoDB for data storage.
*   **FinTweet Frontend (React.js)**: A single-page application that provides the user interface. It communicates with the Node.js backend to fetch and display data, offering an interactive and responsive user experience.
*   **Flask ML Service (Python/Flask)**: A dedicated service responsible for machine learning tasks. It fetches historical stock data using `yfinance`, performs sentiment analysis on tweets using FinBERT, and provides stock price predictions using a pre-trained Keras model.

## Implemented Features

### Frontend Features:

*   **User Authentication**: Secure login, registration, and logout functionality with persistent user sessions.
*   **Interactive Dashboard**: Displays real-time stock data, sentiment graphs, and a tweet stream.
*   **Watchlist Management**: Users can add and remove stocks from their personalized watchlist.
*   **Order Management**: View user's own orders, peer-to-peer orders, and functionality to create or cancel orders.
*   **Real-time Notifications**: In-app notifications for important updates.
*   **Company Search**: Search for specific companies and view their detailed information.
*   **Popular Stocks**: A curated list of popular US and Indian stocks for quick access.
*   **Responsive Design**: Optimized for various screen sizes and includes a dark mode.

### Backend Features:

*   **REST API**: Provides endpoints for tweets, stocks, sentiment data, and dashboard aggregates.
*   **MongoDB Integration**: Uses Mongoose for object data modeling and interaction with the MongoDB database.
*   **WebSocket Support**: Enables real-time updates for dynamic content.
*   **Rate Limiting**: Implements rate limiting to manage external API calls efficiently.
*   **Data Caching**: Caches stock data to reduce redundant requests and improve performance.
*   **YFinance Integration**: Utilizes `yfinance` (via a Python script) for fetching comprehensive stock market data.

### Flask ML Service Features:

*   **Stock Price Prediction**: Loads and uses a pre-trained Keras model (`stock_predictor.keras`) to predict stock prices.
*   **Sentiment Analysis**: Employs the FinBERT model (`yiyanghkust/finbert-tone`) for analyzing sentiment from textual data, particularly tweets.
*   **Data Preprocessing**: Includes robust scalers (`feature_scalers.pkl`, `y_scaler.pkl`) for preparing data for the prediction model.
*   **YFinance Data Fetching**: Integrates with `yfinance` to retrieve historical stock data for analysis and prediction.

## Chart Features (Frontend)

The frontend features an advanced interactive line chart for visualizing stock prices:

*   **Multiple Timeframes**: View stock data across different timeframes (e.g., 1 Day, 1 Week, 1 Month).
*   **Interactive Tooltips**: Hover over the chart to see precise date, time, and price information.
*   **Dynamic Scaling**: Automatically adjusts price and time scales based on the displayed data.
*   **Visual Enhancements**: Includes grid lines, clear labels, and a gradient fill for better readability.
*   **Crosshair Functionality**: Displays a crosshair on hover for precise data point identification.

## How to Run Each Component

To get the FinTweet project up and running, follow the instructions for each component below. Ensure you have Node.js (with npm), Python (with pip), and MongoDB installed on your system.

### 1. FinTweet Backend

This is a Node.js application built with Express and MongoDB. It provides the REST API for the frontend.

1.  **Navigate to the backend directory:**
    ```bash
    cd fin-tweet-backend
    ```

2.  **Install Dependencies:**
    ```bash
    npm install
    ```

3.  **Configure Environment Variables:**
    Create a `.env` file in the `fin-tweet-backend` directory and add your MongoDB connection string. If you plan to use any external APIs that require keys, add them here as well. For example:
    ```
    MONGO_URI=''
    PORT=5000
    ```

4.  **Start Development Server:**
    ```bash
    npm run dev
    ```
    The backend server will typically run on `http://localhost:5000`.

### 2. FinTweet Frontend

This is a React.js application that serves as the user interface for FinTweet. It consumes data from the backend API.

1.  **Navigate to the frontend directory:**
    ```bash
    cd fin-tweet-frontend
    ```

2.  **Install Dependencies:**
    ```bash
    npm install
    ```

3.  **Start Development Server:**
    ```bash
    npm start
    ```
    The frontend application will typically open in your browser at `http://localhost:3000`.

### 3. Flask ML Service

This Flask application provides the machine learning capabilities, including stock price prediction and FinBERT-based sentiment analysis for tweets.

1.  **Navigate to the Flask service directory:**
    ```bash
    cd flask
    ```
2. **Crete a Virtual Environment:**
   ```bash
   python -m venv venv
   venv\Scripts\activate
   ```

3.  **Install Dependencies:**
    It's recommended to use a Python virtual environment.
    ```bash
    pip install -r requirements.txt
    ```

4.  **Run the Flask Application:**
    ```bash
    python app.py
    ```
    The Flask server will typically run on `http://localhost:5001` (or another port if configured).

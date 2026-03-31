# api-security-basanisaicharan

import os
import requests
from dotenv import load_dotenv

# Load environment variables from .env file
load_dotenv()

API_KEY = os.getenv("API_KEY")

if not API_KEY:
    raise ValueError("API key not found. Please set it in the .env file.")

BASE_URL = "https://api.openweathermap.org/data/2.5/weather"


def get_weather(city):
    params = {
        "q": city,
        "appid": API_KEY,
        "units": "metric"
    }

    try:
        response = requests.get(BASE_URL, params=params)

        # Handle rate limiting (Task 2)
        if response.status_code == 429:
            return "⚠️ Rate limit exceeded. Please wait and try again."

        # Handle other errors
        elif response.status_code != 200:
            return f"⚠️ Error: Unable to fetch data (Status Code: {response.status_code})"

        data = response.json()

        temp = data["main"]["temp"]
        weather = data["weather"][0]["description"]

        return f"Temperature: {temp}°C, Condition: {weather}"

    except requests.exceptions.RequestException:
        return "⚠️ Network error. Please check your internet connection."


if __name__ == "__main__":
    city = input("Enter city: ")

    # Privacy Protection (Task 3)
    # We do NOT log or print the user's city because location data is considered
    # personal/sensitive data under GDPR and similar privacy laws.
    # Logging it without consent violates user privacy and company policy.

    result = get_weather(city)
    print(result)

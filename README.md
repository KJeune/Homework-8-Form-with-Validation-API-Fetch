<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Developer Meetup Registration</title>
  <link rel="stylesheet" href="style.css" />
</head>
<body>
  <main class="container">
    <h1>Developer Meetup Registration</h1>
    <p class="subtitle">Sign up to reserve your spot and check your local event forecast.</p>

    <!-- novalidate disables default browser tooltips so our custom DOM validation runs -->
    <form id="registration-form" novalidate>
      
      <!-- Field 1: Full Name (text) -->
      <div class="form-group">
        <label for="full-name">Full Name</label>
        <input type="text" id="full-name" name="fullName" placeholder="Jane Doe" required />
        <span class="error-message" id="name-error" aria-live="polite"></span>
      </div>

      <!-- Field 2: Email Address (email) -->
      <div class="form-group">
        <label for="email">Email Address</label>
        <input type="email" id="email" name="email" placeholder="jane@example.com" required />
        <span class="error-message" id="email-error" aria-live="polite"></span>
      </div>

      <!-- Field 3: Phone Number (tel) -->
      <div class="form-group">
        <label for="phone">Phone Number (10 digits)</label>
        <input type="tel" id="phone" name="phone" placeholder="555-123-4567" required />
        <span class="error-message" id="phone-error" aria-live="polite"></span>
      </div>

      <!-- Field 4: City (text - used for the Bonus API fetch) -->
      <div class="form-group">
        <label for="city">City</label>
        <input type="text" id="city" name="city" placeholder="Lakeland" required />
        <span class="error-message" id="city-error" aria-live="polite"></span>
      </div>

      <button type="submit">Complete Registration</button>
    </form>

    <!-- Result & Bonus API Output Area -->
    <section id="result-container" class="hidden" aria-live="polite"></section>
  </main>
* {
  box-sizing: border-box;
  font-family: system-ui, -apple-system, sans-serif;
}

body {
  background-color: #f4f6f8;
  color: #1f2937;
  display: flex;
  justify-content: center;
  padding: 2rem 1rem;
  margin: 0;
}

.container {
  background: #ffffff;
  padding: 2rem;
  border-radius: 10px;
  box-shadow: 0 4px 12px rgba(0, 0, 0, 0.08);
  width: 100%;
  max-width: 460px;
}

h1 {
  margin-top: 0;
  font-size: 1.5rem;
}

.subtitle {
  color: #6b7280;
  font-size: 0.95rem;
  margin-bottom: 1.5rem;
}

.form-group {
  margin-bottom: 1.25rem;
  display: flex;
  flex-direction: column;
}

label {
  font-weight: 600;
  margin-bottom: 0.35rem;
  font-size: 0.9rem;
}

input {
  padding: 0.65rem 0.75rem;
  border: 1.5px solid #d1d5db;
  border-radius: 6px;
  font-size: 1rem;
  transition: border-color 0.2s;
}

input:focus {
  outline: none;
  border-color: #2563eb;
}

/* Error styling */
input.input-error {
  border-color: #dc2626;
  background-color: #fef2f2;
}

.error-message {
  color: #dc2626;
  font-size: 0.85rem;
  margin-top: 0.3rem;
  min-height: 1.1rem;
}

button {
  width: 100%;
  padding: 0.75rem;
  background-color: #2563eb;
  color: #ffffff;
  border: none;
  border-radius: 6px;
  font-size: 1rem;
  font-weight: 600;
  cursor: pointer;
}

button:hover {
  background-color: #1d4ed8;
}

#result-container {
  margin-top: 1.5rem;
  padding: 1rem;
  border-radius: 6px;
  background-color: #ecfdf5;
  border: 1px solid #10b981;
  color: #065f46;
}

#result-container.api-error {
  background-color: #fef2f2;
  border-color: #dc2626;
  color: #991b1b;
}

.hidden {
  display: none;
}
const form = document.getElementById("registration-form");
const resultContainer = document.getElementById("result-container");

// Input elements
const nameInput = document.getElementById("full-name");
const emailInput = document.getElementById("email");
const phoneInput = document.getElementById("phone");
const cityInput = document.getElementById("city");

// Error display elements
const nameError = document.getElementById("name-error");
const emailError = document.getElementById("email-error");
const phoneError = document.getElementById("phone-error");
const cityError = document.getElementById("city-error");

// Helper to show an error next to a field
function showError(input, errorElement, message) {
  errorElement.textContent = message;
  input.classList.add("input-error");
}

// Helper to clear an error from a field
function clearError(input, errorElement) {
  errorElement.textContent = "";
  input.classList.remove("input-error");
}

// Clear error messages automatically as soon as the user begins correcting a field
const fields = [
  { input: nameInput, error: nameError },
  { input: emailInput, error: emailError },
  { input: phoneInput, error: phoneError },
  { input: cityInput, error: cityError },
];

fields.forEach(({ input, error }) => {
  input.addEventListener("input", () => {
    clearError(input, error);
  });
});

// Form submit handler
form.addEventListener("submit", async (event) => {
  // Prevent page reload
  event.preventDefault();

  let isValid = true;

  // 1. Validate Full Name (empty check)
  if (nameInput.value.trim() === "") {
    showError(nameInput, nameError, "Full name is required.");
    isValid = false;
  }

  // 2. Validate Email (empty check + format check)
  const emailValue = emailInput.value.trim();
  const emailRegex = /^[^\s@]+@[^\s@]+\.[^\s@]+$/;
  if (emailValue === "") {
    showError(emailInput, emailError, "Email address is required.");
    isValid = false;
  } else if (!emailRegex.test(emailValue)) {
    showError(emailInput, emailError, "Please enter a valid email (e.g., name@domain.com).");
    isValid = false;
  }

  // 3. Validate Phone (empty check + 10-digit format check)
  const phoneValue = phoneInput.value.trim();
  const digitsOnly = phoneValue.replace(/\D/g, "");
  if (phoneValue === "") {
    showError(phoneInput, phoneError, "Phone number is required.");
    isValid = false;
  } else if (digitsOnly.length !== 10) {
    showError(phoneInput, phoneError, "Please enter a valid 10-digit phone number.");
    isValid = false;
  }

  // 4. Validate City (empty check)
  const cityValue = cityInput.value.trim();
  if (cityValue === "") {
    showError(cityInput, cityError, "City is required.");
    isValid = false;
  }

  // Stop here if any validation failed
  if (!isValid) {
    resultContainer.classList.add("hidden");
    return;
  }

  // BONUS: Fetch live weather data for the entered city using Open-Meteo (free, no key needed)
  resultContainer.classList.remove("hidden", "api-error");
  resultContainer.textContent = "Registration valid! Fetching local weather...";

  try {
    // Step A: Geocode city name to latitude/longitude
    const geoResponse = await fetch(
      `https://geocoding-api.open-meteo.com/v1/search?name=${encodeURIComponent(cityValue)}&count=1`
    );

    if (!geoResponse.ok) {
      throw new Error(`Geocoding request failed (${geoResponse.status})`);
    }

    const geoData = await geoResponse.json();

    if (!geoData.results || geoData.results.length === 0) {
      throw new Error(`Could not find weather data for "${cityValue}".`);
    }

    const { latitude, longitude, name, country } = geoData.results[0];

    // Step B: Fetch current temperature
    const weatherResponse = await fetch(
      `https://api.open-meteo.com/v1/forecast?latitude=${latitude}&longitude=${longitude}&current_weather=true&temperature_unit=fahrenheit`
    );

    if (!weatherResponse.ok) {
      throw new Error(`Weather request failed (${weatherResponse.status})`);
    }

    const weatherData = await weatherResponse.json();
    const temp = weatherData.current_weather.temperature;

    // Display success & API result in the DOM
    resultContainer.innerHTML = `
      <strong>Registration Confirmed, ${nameInput.value.trim()}!</strong><br>
      Confirmation sent to <em>${emailValue}</em>.<br>
      Current weather in ${name}, ${country}: <strong>${temp}°F</strong>.
    `;
  } catch (error) {
    // Handle network or HTTP errors gracefully in the DOM
    resultContainer.classList.add("api-error");
    resultContainer.textContent = `Form submitted, but API lookup failed: ${error.message}`;
  }
});
  <script src="script.js"></script>
</body>
</html>

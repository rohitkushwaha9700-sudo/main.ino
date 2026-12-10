#include <WiFi.h>
#include <HTTPClient.h>

// Wi-Fi credentials (use "Wokwi-GUEST" with empty password in Wokwi simulator)
const char* WIFI_SSID = "Wokwi-GUEST";
const char* WIFI_PASSWORD = "";

// Endpoint for telemetry/status updates
const char* TELEMETRY_URL = "https://httpbin.org/post";

// Hardware pin definitions
const int SENSOR_PIN = 34;        // Analog sensor (Potentiometer / LDR / NTC)
const int HEARTBEAT_LED_PIN = 2;  // Non-blocking status / heartbeat LED
const int ACTUATOR_PIN = 25;      // Relay / Buzzer / Alert LED

// Non-blocking intervals (in milliseconds)
const unsigned long HEARTBEAT_INTERVAL_MS = 150;
const unsigned long SENSOR_INTERVAL_MS = 1000;
const unsigned long ACTUATOR_HOLD_MS = 3000;
const unsigned long TELEMETRY_INTERVAL_MS = 5000;

// System threshold
const int SENSOR_THRESHOLD = 2200; // ESP32 ADC range: 0 - 4095

// State & timer variables
unsigned long lastHeartbeatTime = 0;
unsigned long lastSensorTime = 0;
unsigned long actuatorStartTime = 0;
unsigned long lastTelemetryTime = 0;

bool heartbeatState = false;
bool actuatorActive = false;
int latestSensorValue = 0;
bool latestAlertState = false;

void ensureWiFiConnected() {
  if (WiFi.status() == WL_CONNECTED) {
    return;
  }

  WiFi.mode(WIFI_STA);
  WiFi.begin(WIFI_SSID, WIFI_PASSWORD);

  unsigned long startAttempt = millis();
  Serial.print("Connecting to Wi-Fi");
  while (WiFi.status() != WL_CONNECTED && (millis() - startAttempt < 10000)) {
    delay(250);
    Serial.print(".");
  }

  if (WiFi.status() == WL_CONNECTED) {
    Serial.println("\nWi-Fi Connected | IP: " + WiFi.localIP().toString());
  } else {
    Serial.println("\nWi-Fi not yet connected (non-blocking retry next cycle)");
  }
}

void updateHeartbeat(unsigned long now) {
  if (now - lastHeartbeatTime >= HEARTBEAT_INTERVAL_MS) {
    lastHeartbeatTime = now;
    heartbeatState = !heartbeatState;

    // Solid ON when Wi-Fi is connected, fast blink when disconnected
    if (WiFi.status() == WL_CONNECTED) {
      digitalWrite(HEARTBEAT_LED_PIN, HIGH);
    } else {
      digitalWrite(HEARTBEAT_LED_PIN, heartbeatState ? HIGH : LOW);
    }
  }
}

void updateSensorAndActuator(unsigned long now) {
  if (now - lastSensorTime >= SENSOR_INTERVAL_MS) {
    lastSensorTime = now;

    latestSensorValue = analogRead(SENSOR_PIN);
    bool thresholdTriggered = (latestSensorValue >= SENSOR_THRESHOLD);

    if (thresholdTriggered) {
      actuatorActive = true;
      actuatorStartTime = now;
      latestAlertState = true;
      digitalWrite(ACTUATOR_PIN, HIGH);
    }

    Serial.print("[Sensor] Value: ");
    Serial.print(latestSensorValue);
    Serial.print(" | Threshold: ");
    Serial.print(SENSOR_THRESHOLD);
    Serial.print(" | Actuator: ");
    Serial.println(actuatorActive ? "ACTIVE" : "IDLE");
  }

  // Non-blocking hold duration for actuator after trigger
  if (actuatorActive && (now - actuatorStartTime >= ACTUATOR_HOLD_MS)) {
    actuatorActive = false;
    latestAlertState = thresholdTriggeredOrStillHigh();
    if (!latestAlertState) {
      digitalWrite(ACTUATOR_PIN, LOW);
      Serial.println("[Actuator] Hold period completed -> OFF");
    }
  }
}

bool thresholdTriggeredOrStillHigh() {
  int currentVal = analogRead(SENSOR_PIN);
  if (currentVal >= SENSOR_THRESHOLD) {
    actuatorStartTime = millis();
    actuatorActive = true;
    digitalWrite(ACTUATOR_PIN, HIGH);
    return true;
  }
  return false;
}

void sendTelemetry(unsigned long now) {
  if (now - lastTelemetryTime < TELEMETRY_INTERVAL_MS) {
    return;
  }
  lastTelemetryTime = now;

  if (WiFi.status() != WL_CONNECTED) {
    Serial.println("[Telemetry] Skipped - Wi-Fi disconnected");
    return;
  }

  HTTPClient http;
  http.begin(TELEMETRY_URL);
  http.addHeader("Content-Type", "application/json");

  String jsonPayload = "{";
  jsonPayload += "\"task\":\"04-capstone\",";
  jsonPayload += "\"uptime_ms\":" + String(now) + ",";
  jsonPayload += "\"sensor_value\":" + String(latestSensorValue) + ",";
  jsonPayload += "\"alert_active\":" + String(actuatorActive ? "true" : "false") + ",";
  jsonPayload += "\"rssi\":" + String(WiFi.RSSI());
  jsonPayload += "}";

  int httpCode = http.POST(jsonPayload);
  if (httpCode > 0) {
    Serial.print("[Telemetry] POST Success | HTTP Status: ");
    Serial.println(httpCode);
  } else {
    Serial.print("[Telemetry] POST Failed | Error: ");
    Serial.println(http.errorToString(httpCode));
  }
  http.end();
}

void setup() {
  Serial.begin(115200);
  pin

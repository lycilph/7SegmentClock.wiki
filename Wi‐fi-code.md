```
#include <WiFi.h>
#include <WebServer.h>
#include <Preferences.h>

Preferences preferences;
WebServer server(80);

// Change these if you want a custom AP name/password
const char* ap_ssid = "ESP32_Setup";
const char* ap_password = "12345678";

// How long to wait for Wi-Fi connection before falling back to AP mode
const unsigned long WIFI_CONNECT_TIMEOUT = 10000; // ms

// Function prototypes
void startAPMode();
void startWebServer();
void handleRoot();
void handleSave();
void handleRescan();

void setup() {
  Serial.begin(115200);
  delay(500);

  preferences.begin("wifi", false);

  String ssid = preferences.getString("ssid", "");
  String pass = preferences.getString("password", "");

  if (ssid != "") {
    Serial.printf("Found stored WiFi credentials: SSID=%s\n", ssid.c_str());
    WiFi.begin(ssid.c_str(), pass.c_str());

    unsigned long startAttempt = millis();
    while (WiFi.status() != WL_CONNECTED && millis() - startAttempt < WIFI_CONNECT_TIMEOUT) {
      delay(500);
      Serial.print(".");
    }
    Serial.println();

    if (WiFi.status() == WL_CONNECTED) {
      Serial.println("Connected to WiFi!");
      Serial.print("IP Address: ");
      Serial.println(WiFi.localIP());
      return; // Normal operation starts here
    } else {
      Serial.println("WiFi connection failed. Starting AP mode...");
      startAPMode();
    }
  } else {
    Serial.println("No stored credentials. Starting AP mode...");
    startAPMode();
  }
}

void loop() {
  server.handleClient();
}

void startAPMode() {
  WiFi.mode(WIFI_AP);
  WiFi.softAP(ap_ssid, ap_password);

  Serial.print("AP IP address: ");
  Serial.println(WiFi.softAPIP());

  startWebServer();
}

void startWebServer() {
  server.on("/", handleRoot);
  server.on("/save", handleSave);
  server.on("/rescan", handleRescan);
  server.begin();
  Serial.println("Web server started");
}

void handleRoot() {
  // Scan for available networks
  int n = WiFi.scanNetworks();
  Serial.printf("Found %d networks\n", n);

  String html = "<!DOCTYPE html><html><body>"
                "<h1>WiFi Setup</h1>"
                "<form action='/save' method='GET'>"
                "SSID: <select name='ssid'>";

  if (n == 0) {
    html += "<option value=''>No networks found</option>";
  } else {
    for (int i = 0; i < n; ++i) {
      String ssid = WiFi.SSID(i);
      int rssi = WiFi.RSSI(i);
      int quality = map(rssi, -100, -50, 0, 100); // rough signal quality %
      if (quality < 0) quality = 0;
      if (quality > 100) quality = 100;

      html += "<option value='" + ssid + "'>" + ssid + " (" + String(quality) + "%)</option>";
    }
  }

  html += "</select><br>"
          "Password: <input type='password' name='password'><br>"
          "<input type='submit' value='Save'>"
          "</form><br>"
          "<form action='/rescan' method='GET'>"
          "<input type='submit' value='Rescan Networks'>"
          "</form></body></html>";

  server.send(200, "text/html", html);
}

void handleSave() {
  if (server.hasArg("ssid") && server.hasArg("password")) {
    String ssid = server.arg("ssid");
    String pass = server.arg("password");

    preferences.putString("ssid", ssid);
    preferences.putString("password", pass);

    String response = "<html><body><h1>Saved!</h1><p>Rebooting...</p></body></html>";
    server.send(200, "text/html", response);

    delay(1000);
    ESP.restart();
  } else {
    server.send(400, "text/plain", "Missing SSID or password");
  }
}

void handleRescan() {
  // Simply redirect back to root, which will re-scan

  server.sendHeader("Location", "/", true);
  server.send(302, "text/plain", "");
}
```
# 💻 Código do Projeto

## 📜 Código Arduino

```cpp
#include <SPI.h>
#include <Ethernet.h>

byte mac[6] = { 0x90, 0xA2, 0xDA, 0x57, 0xB0, 0x2D };

EthernetServer server(80);

void setup() {
  Serial.begin(9600);
  Ethernet.begin(mac);
  server.begin();

  Serial.println("Arduino Ethernet Shield");

  Serial.print("IP: ");
  Serial.println(Ethernet.localIP());

  Serial.print("Máscara de sub-rede: ");
  Serial.println(Ethernet.subnetMask());

  Serial.print("Gateway: ");
  Serial.println(Ethernet.gatewayIP());

  Serial.print("DNS: ");
  Serial.println(Ethernet.dnsServerIP());
}

void loop() {
}
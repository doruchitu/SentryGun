# 🎯 Autonomous Sentry Gun — Raspberry Pi Pico

![Status](https://img.shields.io/badge/Status-Completed-success)
![Platform](https://img.shields.io/badge/Platform-Raspberry%20Pi%20Pico-C51A4A?logo=raspberrypi)
![Language](https://img.shields.io/badge/Language-C%20%2F%20C%2B%2B%20SDK-00599C?logo=c)

Sistem autonom de supraveghere și avertizare construit pe **Raspberry Pi Pico** (C/C++ SDK). Turela baleiază continuu o zonă, detectează mișcarea prin 4 senzori PIR, marchează ținta cu laser, declanșează o alarmă acustică și oferă o fereastră non-blocking de **4 secunde** pentru dezarmare prin card RFID.

---

## 📋 Cuprins
- [Funcționalități Principale](#-funcționalități-principale)
- [Arhitectură și Flux de Lucru](#-arhitectură-și-flux-de-lucru)
- [Componente Hardware](#-componente-hardware)
- [Pinout și Conexiuni](#-pinout-și-conexiuni)
- [Structura Proiectului](#-structura-proiectului)
- [Instalare, Configurare și Utilizare](#-instalare-configurare-și-utilizare)
- [Documentație](#-documentație)

---

## ✨ Funcționalități Principale

* **Patrulare Simetrică:** Motorul pas cu pas `28BYJ-48` execută o cursă continuă și precisă în jurul punctului central (`0°`), fără blocarea execuției principale.
* **Detecție Multi-Zonă:** Monitorizare simultană a 4 senzori PIR (`GP12`–`GP15`) cu rezistențe pull-down interne activate pentru eliminarea alarmelor false.
* **Fereastră de Validare RFID (Non-Blocking):** La detectarea mișcării, motorul se oprește, laserul și buzzer-ul pornesc, iar sistemul așteaptă **4 secunde** autentificarea:
  * **Card Autorizat:** Dezactivează instant alarma și reia patrularea.
  * **Card Neautorizat / Expirare Timp:** Alarma continuă încă 3 secunde (alertă intrus), apoi sistemul revine în modul de patrulare.
* **Mod Parcare / Standby (Homing Software):** Un card dedicat de administrare readuce motorul exact la `0°` (indiferent din ce sens se află), decuplează bobinele (`motor_release`) pentru a preveni încălzirea și pregătește sistemul pentru deconectare în siguranță.

---

## 🔄 Arhitectură și Flux de Lucru

```text
[PORNIRE (0°)] ──► [PATRULARE SIMETRICĂ] ◄───────────────────────┐
                        │                                        │
        ┌───────────────┴───────────────┐                        │
        ▼ (Card Parcare)                ▼ (Mișcare PIR)          │
[REVENIRE LA 0°]                [STOP MOTOR + LASER + BUZZER]    │
        │                               │                        │
        ▼                               ▼                        │
[STANDBY (Bobine OFF)]          [FEREASTRĂ RFID (4s)]            │
        │                         ├── Card Valid ────────────────┤
        └── (Card Autorizat) ─────┴── Timeout (+3s Alarmă) ──────┘

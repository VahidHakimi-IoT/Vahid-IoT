import flet as ft
from datetime import datetime


class SmartHomeController:
    def __init__(self, page: ft.Page):
        self.page = page
        self.page.title = "Smart Home Controller + Simulator"
        self.page.bgcolor = "#FFFFFF"
        self.page.padding = 0

        # Define theme colors
        self.theme = {
            "text": "#212121",
            "accent": "#1976D2",
            "muted": "#9E9E9E",
            "card_bg": "#FAFAFA"
        }

        # Device states
        self.devices = {
            "light1": {"name": "Living Room Light", "type": "light", "state": False, "power": 10, "history": []},
            "door1": {"name": "Front Door", "type": "door", "state": True, "power": 0, "history": []},
            "thermostat1": {"name": "Thermostat", "type": "thermostat", "value": 22.0, "power": 50, "history": []},
            "fan1": {"name": "Ceiling Fan", "type": "fan", "value": 0, "power": 20, "history": []}
        }

        self.content = ft.Column(expand=True)
        self.build_ui()

    def get_timestamp(self):
        return datetime.now().strftime("%H:%M:%S")

    def log_action(self, device_id, action):
        timestamp = self.get_timestamp()
        self.devices[device_id]["history"].insert(
            0, {"time": timestamp, "action": action, "user": "User"})
        self.devices[device_id]["history"] = self.devices[device_id]["history"][:10]

    def build_ui(self):
        def nav_click(e, view):
            if view == "overview":
                self.show_overview()
            else:
                self.show_statistics()

        self.navbar = ft.Container(
            content=ft.Row([
                ft.Text("Smart Home Controller", size=24,
                        weight=ft.FontWeight.W_400),
                ft.Row([
                    ft.TextButton(
                        "Overview", on_click=lambda e: nav_click(e, "overview")),
                    ft.TextButton(
                        "Statistics", on_click=lambda e: nav_click(e, "statistics")),
                ], spacing=10),
            ], alignment=ft.MainAxisAlignment.SPACE_BETWEEN),
            padding=ft.padding.symmetric(horizontal=20, vertical=15),
            border=ft.border.only(bottom=ft.BorderSide(1, "#E0E0E0"))
        )

        self.page.add(self.navbar)
        self.page.add(self.content)
        self.show_overview()

    def device_card(self, device_id):
        d = self.devices[device_id]
        dtype = d["type"]

        # Main icon and color
        if dtype == "light":
            icon = ft.Icons.LIGHTBULB
            color = "#FFD600" if d.get("state") else self.theme["muted"]
            subtitle = f"{'ON' if d.get('state') else 'OFF'} • {d['power']}W"
        elif dtype == "door":
            icon = ft.Icons.MEETING_ROOM_OUTLINED
            color = "#8BC34A" if d.get("state") else self.theme["muted"]
            subtitle = f"{'LOCKED' if d.get('state') else 'UNLOCKED'} • {d['power']}W"
        elif dtype == "thermostat":
            icon = ft.Icons.THERMOSTAT
            color = self.theme["accent"]
            subtitle = f"{d['value']}°C • ~{int(d['power'] * (d['value']/30))}W"
        elif dtype == "fan":
            icon = ft.Icons.AIR
            color = self.theme["accent"]
            subtitle = f"Speed {d['value']}/3 • ~{int(d['power']*(d['value']/3))}W"

        # Toggle functions
        def toggle_light(e):
            d["state"] = not d["state"]
            self.log_action(device_id, "ON" if d["state"] else "OFF")
            self.show_overview()

        def toggle_door(e):
            d["state"] = not d["state"]
            self.log_action(device_id, "LOCKED" if d["state"] else "UNLOCKED")
            self.show_overview()

        def slider_change(e):
            d["value"] = round(e.control.value, 1)
            self.log_action(
                device_id, f"{'Temp' if dtype == 'thermostat' else 'Speed'} set to {d['value']}")
            self.show_overview()

        def show_details(e):
            self.show_device_details(device_id)

        # Card layout
        controls = [
            ft.Row([
                ft.Icon(icon, color=color, size=28),
                ft.Text(d["name"], size=16, weight=ft.FontWeight.BOLD,
                        color=self.theme["text"])
            ]),
            ft.Container(height=8),
            ft.Text(subtitle, size=14, color=color),
        ]

        # Add slider for thermostat/fan
        if dtype in ["thermostat", "fan"]:
            controls.append(
                ft.Slider(
                    min=15 if dtype == "thermostat" else 0,
                    max=30 if dtype == "thermostat" else 3,
                    divisions=15 if dtype == "thermostat" else 3,
                    value=d["value"],
                    on_change_end=slider_change,
                    active_color=self.theme["accent"],
                    inactive_color="#555555",
                    label="{value}°C" if dtype == "thermostat" else "Speed {value}"
                )
            )

        # Add buttons
        buttons = [ft.TextButton("Details", on_click=show_details, style=ft.ButtonStyle(
            color=self.theme["accent"]))]
        if dtype == "light":
            buttons.append(ft.OutlinedButton(
                "Turn OFF" if d["state"] else "Turn ON",
                on_click=toggle_light,
                style=ft.ButtonStyle(color=color, side=ft.BorderSide(1, color))
            ))
        elif dtype == "door":
            buttons.append(ft.OutlinedButton(
                "Lock" if not d["state"] else "Unlock",
                on_click=toggle_door,
                style=ft.ButtonStyle(color=color, side=ft.BorderSide(1, color))
            ))

        controls.append(
            ft.Row(buttons, alignment=ft.MainAxisAlignment.SPACE_BETWEEN))

        return ft.Container(
            content=ft.Column(controls, spacing=10),
            padding=20,
            width=250,
            bgcolor=self.theme["card_bg"],
            border_radius=10,
            border=ft.border.all(1, "#333333"),
        )

    def show_overview(self):
        self.content.controls.clear()
        device_cards = [self.device_card(did) for did in self.devices]
        self.content.controls.append(ft.Column(device_cards, spacing=20))
        self.page.update()

    def show_device_details(self, device_id):
        self.content.controls.clear()
        device = self.devices[device_id]

        if device["type"] == "light":
            state_text = "ON" if device["state"] else "OFF"
        elif device["type"] == "door":
            state_text = "LOCKED" if device["state"] else "UNLOCKED"
        elif device["type"] == "thermostat":
            state_text = f"{device['value']} °C"
        else:
            state_text = f"Speed: {device['value']}"

        def go_back(e):
            self.show_overview()

        history_items = [ft.Text(f"{h['time']} - {h['action']} ({h['user']})", size=14)
                         for h in device["history"][:5]] or [ft.Text("No recent actions", size=14, italic=True)]

        details_view = ft.Container(
            content=ft.Column([
                ft.Text(f"{device['name']} details",
                        size=28, weight=ft.FontWeight.BOLD),
                ft.Container(height=15),
                ft.Text(f"ID: {device_id}", size=16),
                ft.Text(f"Type: {device['type']}", size=16),
                ft.Text(f"State: {state_text}", size=16),
                ft.Container(height=30),
                ft.Text("Recent actions", size=22, weight=ft.FontWeight.BOLD),
                ft.Container(height=10),
                ft.Column(history_items, spacing=5),
                ft.Container(height=20),
                ft.OutlinedButton("Back to overview", on_click=go_back),
            ]),
            padding=30,
            bgcolor="#FFFFFF",
            border_radius=10,
            border=ft.border.all(1, "#E0E0E0"),
            margin=20
        )

        self.content.controls.append(details_view)
        self.page.update()

    def show_statistics(self):
        self.content.controls.clear()
        self.content.controls.append(
            ft.Text("Statistics will go here...", size=22))
        self.page.update()


def main(page: ft.Page):
    page.scroll = ft.ScrollMode.AUTO
    SmartHomeController(page)


ft.app(target=main)


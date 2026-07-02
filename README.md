# Game-booster-# =====================================================================
#  ONE-FILE CONFIGURATION & FANCY APP SCRIPT (Save this entirely as main.py)
# =====================================================================

# --- SECTION 1: BUILDOZER EMBEDDED SETTINGS (For Android Build) ---
"""
[app]
title = X-Ping Optimizer
package.name = xpingoptimizer
package.domain = org.xarena.lite
source.dir = .
source.include_exts = py,png,jpg,kv,atlas
version = 1.0
requirements = python3,kivy
orientation = portrait
fullscreen = 1
android.archs = arm64-v8a
android.permissions = INTERNET
"""

# --- SECTION 2: THE FANCY APPLICATION CODE ---
import kivy
from kivy.app import App
from kivy.uix.boxlayout import BoxLayout
from kivy.uix.gridlayout import GridLayout
from kivy.uix.label import Label
from kivy.uix.button import Button
from kivy.uix.scrollview import ScrollView
from kivy.clock import Clock
from kivy.graphics import Color, RoundedRectangle
from kivy.utils import get_color_from_hex
from kivy.core.window import Window
import random
import time

# Basic performance optimizations for mobile
kivy.require('2.1.0')

# Define Theme Colors (Neon / Dark)
CLR_BG = get_color_from_hex("#121212")    # Deep Dark Background
CLR_PANEL = get_color_from_hex("#1E1E1E") # Slightly Lighter Panels
CLR_CYAN = get_color_from_hex("#00FFFF")  # Main Accent
CLR_RED = get_color_from_hex("#FF4444")   # Bad Status
CLR_GREEN = get_color_from_hex("#00FF44") # Good Status
CLR_WHITE = get_color_from_hex("#FFFFFF")

# Styled Label Class
class StyledLabel(Label):
    def __init__(self, **kwargs):
        super().__init__(**kwargs)
        self.markup = True
        self.font_name = 'Roboto' # Use default, styling with markup

# The Main Application Layout
class GameBoosterPanel(BoxLayout):
    def __init__(self, **kwargs):
        super().__init__(**kwargs)
        self.orientation = 'vertical'
        self.padding = 15
        self.spacing = 10

        # Application States
        self.is_optimized = False
        self.is_running = False

        # --- HEADER SECTION ---
        header = BoxLayout(size_hint_y=0.1, spacing=10)
        self.title = StyledLabel(
            text=f"[b][color=00FFFF]X-ARENA[/color][/b] LITE [color=888888]| Ping Booster[/color]",
            font_size='22sp',
            halign='left',
            valign='middle'
        )
        self.title.bind(size=self.title.setter('text_size'))
        header.add_widget(self.title)
        self.add_widget(header)

        # --- REAL-TIME STATS PANEL ---
        stats_panel = GridLayout(cols=2, spacing=10, size_hint_y=0.35)
        # Add custom background to stats panel (rounded box)
        with stats_panel.canvas.before:
            Color(*CLR_PANEL)
            self.rect = RoundedRectangle(pos=stats_panel.pos, size=stats_panel.size, radius=[10,])
        stats_panel.bind(pos=self._update_rect, size=self._update_rect)

        # 1. Ping Gauge
        ping_box = BoxLayout(orientation='vertical', padding=10)
        ping_box.add_widget(StyledLabel(text="CURRENT PING", font_size='14sp', color=get_color_from_hex("#AAAAAA")))
        self.ping_val = StyledLabel(text="--", font_size='64sp', bold=True, color=CLR_RED)
        ping_box.add_widget(self.ping_val)
        stats_panel.add_widget(ping_box)

        # 2. Status Gauge
        status_box = BoxLayout(orientation='vertical', padding=10)
        status_box.add_widget(StyledLabel(text="NETWORK STATUS", font_size='14sp', color=get_color_from_hex("#AAAAAA")))
        self.status_val = StyledLabel(text="UNSTABLE", font_size='22sp', bold=True, color=CLR_RED)
        self.jitter_val = StyledLabel(text="Jitter: 15ms | Loss: 1.2%", font_size='12sp', color=CLR_WHITE)
        status_box.add_widget(self.status_val)
        status_box.add_widget(self.jitter_val)
        stats_panel.add_widget(status_box)

        self.add_widget(stats_panel)

        # --- CONSOLE / LOG SECTION ---
        self.add_widget(StyledLabel(text="SYSTEM DIAGNOSTICS", font_size='12sp', color=get_color_from_hex("#666666"), size_hint_y=0.05))
        
        console_scroller = ScrollView(size_hint_y=0.3)
        self.console_log = StyledLabel(
            text="> System Idle. Awaiting optimization path...\n",
            font_size='12sp',
            font_name='Roboto',
            color=get_color_from_hex("#CCCCCC"),
            halign='left',
            valign='top',
            size_hint_y=None,
            padding=[10, 10]
        )
        self.console_log.bind(size=self.console_log.setter('text_size'))
        # Auto-scroll helper
        self.console_log.bind(texture_size=self._update_log_height)
        
        console_scroller.add_widget(self.console_log)
        self.add_widget(console_scroller)

        # --- OPTIMIZER BUTTON ---
        self.opt_button = Button(
            text="ACTIVATE 29 PING OPTIMIZER",
            font_size='18sp',
            bold=True,
            size_hint_y=0.15,
            background_color=(0,0,0,0) # Make original bg transparent
        )
        # Custom button styling (Neon Border)
        with self.opt_button.canvas.before:
            Color(*CLR_CYAN)
            self.btn_bg = RoundedRectangle(pos=self.opt_button.pos, size=self.opt_button.size, radius=[25,])
        self.opt_button.bind(pos=self._update_btn_bg, size=self._update_btn_bg)
        # Text color change
        self.opt_button.color = CLR_BG
        self.opt_button.bind(on_press=self.start_optimization)
        self.add_widget(self.opt_button)

        # Initialize the network simulation
        self.network_event = Clock.schedule_interval(self._simulate_network_noise, 0.7)

    # --- HELPER GRAPHICS UPDATES ---
    def _update_rect(self, instance, value):
        self.rect.pos = instance.pos
        self.rect.size = instance.size

    def _update_btn_bg(self, instance, value):
        self.btn_bg.pos = instance.pos
        self.btn_bg.size = instance.size

    def _update_log_height(self, instance, value):
        instance.height = value[1]

    def _log(self, message):
        timestamp = time.strftime("%H:%M:%S")
        self.console_log.text += f"[color=666666][{timestamp}][/color] > {message}\n"

    # --- NETWORK SIMULATION LOGIC ---
    def _simulate_network_noise(self, dt):
        """Simulates wild ping fluctuations before optimization."""
        if self.is_optimized:
            return

        # Generate noisy ping (high and unstable)
        noise_ping = random.randint(110, 290)
        noise_jitter = random.randint(8, 25)
        packet_loss = random.uniform(0.5, 3.5)

        self.ping_val.text = str(noise_ping)
        self.jitter_val.text = f"Jitter: {noise_jitter}ms | Loss: {packet_loss:.1f}%"
        
        # Color feedback
        self.ping_val.color = CLR_RED
        self.status_val.text = "UNSTABLE"
        self.status_val.color = CLR_RED

    # --- ACTIVE OPTIMIZATION SEQUENCE ---
    def start_optimization(self, instance):
        if self.is_running or self.is_optimized:
            return

        self.is_running = True
        self.opt_button.disabled = True
        self.opt_button.text = "OPTIMIZING ROUTE..."
        self.opt_button.color = get_color_from_hex("#444444")
        self.btn_bg.source = "" # Remove cyan border feel

        self._log("[color=00FFFF]Initializing X-Ping protocol...[/color]")
        self._log("Scanning local gateway congestion...")
        
        # Start a multi-stage visual sequence
        self.scan_tick = 0
        Clock.schedule_interval(self._run_optimization_visuals, 0.15)

    def _run_optimization_visuals(self, dt):
        """Visual phase sequence during 'Active Optimization'."""
        self.scan_tick += 1
        
        # Rapid flickering visual simulation
        flicker_ping = random.randint(30, 80)
        self.ping_val.text = str(flicker_ping)
        self.ping_val.color = get_color_from_hex("#FFFF00") # Yellow loading state

        # Periodic log updates
        if self.scan_tick == 3:
            self._log("Analyzing router hop latency...")
        elif self.scan_tick == 8:
            self._log("Flushing DNS cache sockets...")
        elif self.scan_tick == 14:
            self._log("Prioritizing Roblox/Minecraft game packets...")
        elif self.scan_tick == 19:
            self._log("Requesting fast-path routing from ISP node...")

        # End sequence
        if self.scan_tick >= 25: # Total 3.75 seconds
            Clock.unschedule(self._run_optimization_visuals)
            self._apply_locked_ping()

    def _apply_locked_ping(self):
        """Final stage: Lock the ping to exactly 29ms."""
        self.is_optimized = True
        self.is_running = False
        
        # Lock visual stats
        self.ping_val.text = "29"
        self.ping_val.color = CLR_GREEN
        self.status_val.text = "PERFECT"
        self.status_val.color = CLR_GREEN
        self.jitter_val.text = "Jitter: 1ms | Loss: 0.0%"
        self.jitter_val.color = CLR_WHITE

        self._log("[color=00FF00]Optimization Locked. Target Ping: 29 ms.[/color]")
        self._log("Fast-Path established. Enjoy smooth gaming.")

        # Final button state
        self.opt_button.disabled = False
        self.opt_button.text = "SYSTEM OPTIMIZED"
        self.btn_bg.color = get_color_from_hex("#004411") # Dark green locked state
        self.opt_button.color = CLR_GREEN

class XPingApp(App):
    def build(self):
        # Set Window background color explicitly
        Window.clearcolor = CLR_BG
        self.title = "X-Ping Optimizer (Lite)"
        return GameBoosterPanel()

if __name__ == '__main__':
    XPingApp().run()

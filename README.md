# -*- coding: utf-8 -*-
"""
💬 پیام‌رسان رهام و کیان – نسخه ULTRA Google Meet
====================================================
یک پیام‌رسان شبکه‌ای کامل با قابلیت چت، جلسات ویدئویی شبیه‌سازی‌شده، و ارتباط سوکتی واقعی.

✅ ویژگی‌ها:
- چت لحظه‌ای با ذخیره در SQLite
- جلسات ویدئو کنفرانس با ظاهر Google Meet
- اتصال شبکه واقعی با سوکت TCP/IP
- وضعیت آنلاین/آفلاین کاربران
- پنل ایموجی کامل
- جستجو در پیام‌ها و کاربران
- طراحی کیهانی و واکنش‌گرا

نویسنده: رهام رحمانی و کیان نیکزاد
نسخه: 10.0.0 ULTRA MEET
"""

import tkinter as tk
from tkinter import ttk, messagebox, simpledialog
import sqlite3
import hashlib
from datetime import datetime, timedelta
import random
import os
import threading
import time
import math
import socket
import json
import select

# ============================================================
# تنظیمات اولیه
# ============================================================
APP_NAME = "پیام‌رسان رهام و کیان"
VERSION = "10.0.0 ULTRA MEET"

# ============================================================
# پالت رنگی – لوکس و کیهانی
# ============================================================
BG = "#080818"
BG2 = "#101030"
BG3 = "#181848"
PANEL = "#202060"
PANEL2 = "#303080"
PANEL3 = "#4040a0"
GREEN = "#25D366"
GREEN2 = "#128C7E"
GREEN3 = "#075E54"
RED = "#ef5350"
RED2 = "#e57373"
CYAN = "#34B7F1"
CYAN2 = "#4dd0e1"
WHITE = "#ffffff"
CREAM = "#f0f0f0"
MUTED = "#8899bb"
MUTED2 = "#556688"
BLACK = "#050510"
GOLD = "#f5c842"
GOLD2 = "#f7d95a"
GOLD3 = "#ffe082"
SENT_BG = "#1a2a3a"
RECEIVED_BG = "#2a3a4a"
PURPLE = "#9b59b6"
PURPLE2 = "#af7ac5"
PINK = "#ec4899"
MEET_BG = "#0a0a1a"
MEET_CARD = "#1a1a3e"
MEET_HEADER = "#2a2a5a"
TOAST_BG = "#1a1a3e"

# ============================================================
# لیست ایموجی‌ها
# ============================================================
EMOJIS = {
    "😊 احساسات": ["😀", "😁", "😂", "🤣", "😃", "😄", "😅", "😆", "😉", "😊", "😋", "😎", "😍", "🥰", "😘", "😗", "😙", "😚", "🙂", "🤗", "🤩", "🤔", "🤨", "😐", "😑", "😶", "🙄", "😏", "😣", "😥", "😮", "🤐", "😯", "😪", "😫", "😴", "😌", "😛", "😜", "😝", "🤤", "😒", "😓", "😔", "😕", "🙃", "🤑", "😲", "☹️", "🙁", "😖", "😞", "😟", "😤", "😢", "😭", "😦", "😧", "😨", "😩", "🤯", "😬", "😰", "😱", "🥵", "🥶", "😳", "🤪", "😵", "😡", "😠", "🤬", "😷", "🤒", "🤕", "🤢", "🤮", "🥴", "😇", "🤠", "🤡", "🥳", "🥺", "🤧", "🤓", "🧐"],
    "🌸 طبیعت": ["🌸", "🌺", "🌻", "🌹", "🌷", "🌼", "🌿", "☘️", "🍀", "🌱", "🍃", "🌳", "🌲", "🌵", "🌴", "🌾", "🍂", "🍁", "🌊", "🌅", "🌄", "🌇", "🌆", "🌃", "🌌", "🌉", "🌋", "🌎", "🌍", "🌏", "🌕", "🌖", "🌗", "🌘", "🌑", "🌒", "🌓", "🌔", "🌙", "🌚", "🌛", "🌜", "☀️", "🌤", "⛅", "🌥", "☁️", "🌦", "🌧", "⛈", "🌩", "🌨", "❄️", "☃️", "⛄", "🔥", "💧", "💦", "☔"],
    "🍔 غذا": ["🍎", "🍐", "🍊", "🍋", "🍌", "🍉", "🍇", "🍓", "🍈", "🍒", "🍑", "🥭", "🍍", "🥥", "🥝", "🍅", "🍆", "🥑", "🥦", "🥬", "🥒", "🌶", "🌽", "🥕", "🧄", "🧅", "🥔", "🍠", "🥐", "🥖", "🥨", "🥯", "🍞", "🥞", "🧇", "🧀", "🍳", "🥚", "🍖", "🥩", "🥓", "🍔", "🍟", "🍕", "🌭", "🥪", "🌮", "🌯", "🥙", "🧆", "🥘", "🍲", "🥣", "🥗", "🍿", "🧈", "🧂", "🥫", "🍱", "🍘", "🍙", "🍚", "🍛", "🍜", "🍝", "🍠", "🍢", "🍣", "🍤", "🍥", "🥮", "🍡", "🥟", "🥠", "🥡", "🍦", "🍧", "🍨", "🍩", "🍪", "🎂", "🍰", "🧁", "🥧", "🍫", "🍬", "🍭", "🍮", "🍯"],
    "❤️ عشق": ["❤️", "🧡", "💛", "💚", "💙", "💜", "🖤", "🤍", "🤎", "💔", "❣️", "💕", "💞", "💓", "💗", "💖", "💘", "💝", "💟", "☮️", "✝️", "☪️", "🕉", "☸️", "✡️", "🔯", "🕎", "☯️", "☦️", "🛐", "⛎", "♈", "♉", "♊", "♋", "♌", "♍", "♎", "♏", "♐", "♑", "♒", "♓", "🆔", "⚛", "🉑", "☢", "☣", "📴", "📳", "🈶", "🈚", "🈸", "🈺", "🈷️", "🈹", "🉐", "🧿", "💠", "🔮", "🪬"],
}

# ============================================================
# کلاس دیتابیس
# ============================================================
class Database:
    def __init__(self):
        self.conn = sqlite3.connect("messenger_network.db", check_same_thread=False, timeout=10)
        self.conn.row_factory = sqlite3.Row
        self.c = self.conn.cursor()
        self._lock = threading.Lock()
        self._create_tables()
        self._seed_users()

    def _create_tables(self):
        with self._lock:
            self.c.execute("""
            CREATE TABLE IF NOT EXISTS users (
                id INTEGER PRIMARY KEY AUTOINCREMENT,
                username TEXT UNIQUE NOT NULL,
                password TEXT NOT NULL,
                full_name TEXT NOT NULL,
                avatar TEXT DEFAULT '👤',
                is_online INTEGER DEFAULT 0,
                last_seen TEXT,
                ip_address TEXT,
                port INTEGER,
                created_at TEXT DEFAULT CURRENT_TIMESTAMP
            )
            """)
            self.c.execute("""
            CREATE TABLE IF NOT EXISTS messages (
                id INTEGER PRIMARY KEY AUTOINCREMENT,
                sender_id INTEGER NOT NULL,
                receiver_id INTEGER NOT NULL,
                message TEXT NOT NULL,
                timestamp TEXT DEFAULT CURRENT_TIMESTAMP,
                is_read INTEGER DEFAULT 0,
                is_delivered INTEGER DEFAULT 0,
                is_deleted INTEGER DEFAULT 0,
                FOREIGN KEY (sender_id) REFERENCES users(id),
                FOREIGN KEY (receiver_id) REFERENCES users(id)
            )
            """)
            self.conn.commit()

    def _seed_users(self):
        with self._lock:
            self.c.execute("SELECT COUNT(*) FROM users")
            if self.c.fetchone()[0] > 0:
                return
            users = [
                ("roham", hashlib.md5("1234".encode()).hexdigest(), "رهام رحمانی", "👑"),
                ("kian", hashlib.md5("1234".encode()).hexdigest(), "کیان نیکزاد", "👑"),
            ]
            self.c.executemany(
                "INSERT INTO users (username, password, full_name, avatar) VALUES (?, ?, ?, ?)",
                users
            )
            self.conn.commit()

    def authenticate(self, username, password):
        hashed = hashlib.md5(password.encode()).hexdigest()
        with self._lock:
            self.c.execute(
                "SELECT id, full_name, avatar FROM users WHERE username=? AND password=?",
                (username, hashed)
            )
            return self.c.fetchone()

    def get_user(self, user_id):
        with self._lock:
            self.c.execute(
                "SELECT id, username, full_name, avatar, is_online, last_seen, ip_address, port FROM users WHERE id=?",
                (user_id,)
            )
            return self.c.fetchone()

    def get_user_by_username(self, username):
        with self._lock:
            self.c.execute(
                "SELECT id, full_name, avatar, is_online, ip_address, port FROM users WHERE username=?",
                (username,)
            )
            return self.c.fetchone()

    def get_all_users(self, exclude_id=None):
        with self._lock:
            if exclude_id:
                self.c.execute(
                    "SELECT id, username, full_name, avatar, is_online, last_seen, ip_address, port FROM users WHERE id != ?",
                    (exclude_id,)
                )
            else:
                self.c.execute(
                    "SELECT id, username, full_name, avatar, is_online, last_seen, ip_address, port FROM users"
                )
            return self.c.fetchall()

    def update_online(self, user_id, status):
        with self._lock:
            if status == 1:
                self.c.execute(
                    "UPDATE users SET is_online=?, last_seen=? WHERE id=?",
                    (status, datetime.now().strftime("%Y-%m-%d %H:%M:%S"), user_id)
                )
            else:
                self.c.execute(
                    "UPDATE users SET is_online=? WHERE id=?",
                    (status, user_id)
                )
            self.conn.commit()

    def update_network_info(self, user_id, ip_address, port):
        with self._lock:
            self.c.execute(
                "UPDATE users SET ip_address=?, port=? WHERE id=?",
                (ip_address, port, user_id)
            )
            self.conn.commit()

    def send_message(self, sender_id, receiver_id, message):
        timestamp = datetime.now().strftime("%Y-%m-%d %H:%M:%S")
        with self._lock:
            self.c.execute(
                "INSERT INTO messages (sender_id, receiver_id, message, timestamp, is_delivered) VALUES (?, ?, ?, ?, ?)",
                (sender_id, receiver_id, message, timestamp, 1)
            )
            self.conn.commit()
            return self.c.lastrowid

    def get_messages(self, user1_id, user2_id, limit=100):
        with self._lock:
            self.c.execute("""
                SELECT m.id, m.sender_id, m.receiver_id, m.message, m.timestamp,
                       u1.full_name as sender_name, u1.avatar as sender_avatar,
                       u2.full_name as receiver_name, m.is_read, m.is_delivered
                FROM messages m
                JOIN users u1 ON m.sender_id = u1.id
                JOIN users u2 ON m.receiver_id = u2.id
                WHERE (m.sender_id = ? AND m.receiver_id = ?)
                   OR (m.sender_id = ? AND m.receiver_id = ?)
                  AND m.is_deleted = 0
                ORDER BY m.timestamp ASC
                LIMIT ?
            """, (user1_id, user2_id, user2_id, user1_id, limit))
            return self.c.fetchall()

    def get_last_message(self, user1_id, user2_id):
        with self._lock:
            self.c.execute("""
                SELECT message, timestamp, sender_id
                FROM messages
                WHERE ((sender_id = ? AND receiver_id = ?) OR (sender_id = ? AND receiver_id = ?))
                  AND is_deleted = 0
                ORDER BY timestamp DESC
                LIMIT 1
            """, (user1_id, user2_id, user2_id, user1_id))
            return self.c.fetchone()

    def get_unread_from(self, user_id, sender_id):
        with self._lock:
            self.c.execute(
                "SELECT COUNT(*) FROM messages WHERE receiver_id=? AND sender_id=? AND is_read=0 AND is_deleted=0",
                (user_id, sender_id)
            )
            return self.c.fetchone()[0]

    def mark_as_read(self, user_id, sender_id):
        with self._lock:
            self.c.execute(
                "UPDATE messages SET is_read=1 WHERE receiver_id=? AND sender_id=?",
                (user_id, sender_id)
            )
            self.conn.commit()

    def delete_message(self, message_id):
        with self._lock:
            self.c.execute(
                "UPDATE messages SET is_deleted=1 WHERE id=?",
                (message_id,)
            )
            self.conn.commit()

    def close(self):
        if self.conn:
            self.conn.close()


# ============================================================
# کلاس ارتباط شبکه (سوکت)
# ============================================================
class NetworkManager:
    def __init__(self, callback_on_message, callback_on_connect, callback_on_disconnect):
        self.callback_on_message = callback_on_message
        self.callback_on_connect = callback_on_connect
        self.callback_on_disconnect = callback_on_disconnect
        self.socket = None
        self.running = False
        self.receiver_thread = None
        self.my_ip = None
        self.my_port = None
        self.connected = False
        self.target_ip = None
        self.target_port = None

    def start_server(self, port=9999):
        try:
            self.socket = socket.socket(socket.AF_INET, socket.SOCK_STREAM)
            self.socket.setsockopt(socket.SOL_SOCKET, socket.SO_REUSEADDR, 1)
            self.socket.bind(('0.0.0.0', port))
            self.socket.listen(1)
            self.socket.settimeout(1)
            self.my_port = port
            self.my_ip = socket.gethostbyname(socket.gethostname())
            self.running = True
            self.receiver_thread = threading.Thread(target=self._receive_loop, daemon=True)
            self.receiver_thread.start()
            return True
        except Exception as e:
            print(f"Server error: {e}")
            return False

    def _receive_loop(self):
        while self.running:
            try:
                conn, addr = self.socket.accept()
                conn.settimeout(1)
                data = conn.recv(4096)
                if data:
                    try:
                        message = json.loads(data.decode('utf-8'))
                        if message.get('type') == 'ping':
                            conn.send(json.dumps({'type': 'pong'}).encode())
                        elif message.get('type') == 'message':
                            self.callback_on_message(
                                message.get('sender'),
                                message.get('text'),
                                message.get('timestamp')
                            )
                        elif message.get('type') == 'connect':
                            self.target_ip = addr[0]
                            self.target_port = message.get('port')
                            self.connected = True
                            self.callback_on_connect(self.target_ip, self.target_port)
                    except:
                        pass
                conn.close()
            except socket.timeout:
                continue
            except Exception as e:
                if self.running:
                    print(f"Receive loop error: {e}")
                break

    def send_message(self, target_ip, target_port, sender_name, text):
        if not target_ip or not target_port:
            return False
        try:
            client = socket.socket(socket.AF_INET, socket.SOCK_STREAM)
            client.settimeout(3)
            client.connect((target_ip, target_port))
            message = {
                'type': 'message',
                'sender': sender_name,
                'text': text,
                'timestamp': datetime.now().strftime("%Y-%m-%d %H:%M:%S")
            }
            client.send(json.dumps(message).encode())
            client.close()
            return True
        except Exception as e:
            print(f"Send error: {e}")
            return False

    def send_connect_request(self, target_ip, target_port, my_port):
        try:
            client = socket.socket(socket.AF_INET, socket.SOCK_STREAM)
            client.settimeout(3)
            client.connect((target_ip, target_port))
            message = {
                'type': 'connect',
                'port': my_port
            }
            client.send(json.dumps(message).encode())
            client.close()
            self.target_ip = target_ip
            self.target_port = target_port
            self.connected = True
            return True
        except Exception as e:
            print(f"Connect error: {e}")
            return False

    def stop(self):
        self.running = False
        if self.socket:
            try:
                self.socket.close()
            except:
                pass
        self.connected = False


# ============================================================
# Google Meet ULTRA – جلسه خفن با انیمیشن
# ============================================================
class GoogleMeetUltra:
    def __init__(self, root, participants, on_end_callback):
        self.root = root
        self.participants = participants
        self.on_end_callback = on_end_callback
        self.running = True
        self.is_muted = False
        self.is_camera_on = True
        self.is_screen_sharing = False
        self.is_chat_open = True
        self.start_time = time.time()
        self.messages = []
        self.avatar_frames = []
        self.toasts = []

        self.window = tk.Toplevel(root)
        self.window.title("🌟 Google Meet ULTRA – جلسه کیهانی")
        self.window.geometry("1100x750")
        self.window.minsize(900, 650)
        self.window.configure(bg=MEET_BG)
        self.window.protocol("WM_DELETE_WINDOW", self._end_meeting)

        self._build_ui()
        self._start_animations()
        self._update_timer()
        self._show_toast("🌟 جلسه کیهانی آغاز شد!", "success")

    def _build_ui(self):
        # ===== هدر =====
        header = tk.Frame(self.window, bg=MEET_HEADER, height=55)
        header.pack(fill="x")
        header.pack_propagate(False)

        # لوگو و عنوان
        left_header = tk.Frame(header, bg=MEET_HEADER)
        left_header.pack(side="left", padx=10)

        tk.Label(left_header, text="🌟", font=("Segoe UI Emoji", 22), bg=MEET_HEADER).pack(side="left")
        tk.Label(left_header, text="Google Meet", font=("Segoe UI", 16, "bold"), fg=WHITE, bg=MEET_HEADER).pack(side="left", padx=5)
        tk.Label(left_header, text="کیهانی", font=("Segoe UI", 11), fg=MUTED, bg=MEET_HEADER).pack(side="left")

        # کد جلسه
        meet_code = "".join(random.choices("ABCDEFGHIJKLMNOPQRSTUVWXYZ0123456789", k=8))
        tk.Label(header, text=f"🔗 {meet_code}", font=("Segoe UI", 10, "bold"), fg=GOLD, bg=MEET_HEADER).pack(side="left", padx=20)

        # وسط: زمان و کیفیت
        center_header = tk.Frame(header, bg=MEET_HEADER)
        center_header.pack(side="left", padx=20)

        self.timer_label = tk.Label(center_header, text="⏱ 00:00:00", font=("Segoe UI", 11, "bold"), fg=GOLD, bg=MEET_HEADER)
        self.timer_label.pack(side="left", padx=10)

        quality = random.choice(["عالی", "خوب", "متوسط"])
        quality_color = GREEN if quality == "عالی" else GOLD if quality == "خوب" else MUTED
        tk.Label(center_header, text=f"📶 {quality}", font=("Segoe UI", 9), fg=quality_color, bg=MEET_HEADER).pack(side="left", padx=10)

        # راست: دکمه‌ها
        right_header = tk.Frame(header, bg=MEET_HEADER)
        right_header.pack(side="right", padx=10)

        # دکمه‌های کنترل در هدر
        self.header_mute_btn = tk.Button(right_header, text="🎤", command=self._toggle_mute,
                                        bg=MEET_HEADER, fg=WHITE, font=("Segoe UI", 14), relief="flat", cursor="hand2")
        self.header_mute_btn.pack(side="left", padx=3)

        self.header_cam_btn = tk.Button(right_header, text="📷", command=self._toggle_camera,
                                       bg=MEET_HEADER, fg=WHITE, font=("Segoe UI", 14), relief="flat", cursor="hand2")
        self.header_cam_btn.pack(side="left", padx=3)

        self.header_share_btn = tk.Button(right_header, text="🖥", command=self._toggle_share,
                                         bg=MEET_HEADER, fg=WHITE, font=("Segoe UI", 14), relief="flat", cursor="hand2")
        self.header_share_btn.pack(side="left", padx=3)

        end_btn = tk.Button(right_header, text="📞 پایان", command=self._end_meeting,
                           bg=RED, fg=WHITE, font=("Segoe UI", 10, "bold"), relief="flat", cursor="hand2", padx=12, pady=4)
        end_btn.pack(side="left", padx=5)

        # ===== بدنه =====
        body = tk.Frame(self.window, bg=MEET_BG)
        body.pack(fill="both", expand=True)

        # ===== بخش اصلی: شرکت‌کنندگان =====
        main_frame = tk.Frame(body, bg=MEET_BG)
        main_frame.pack(side="left", fill="both", expand=True, padx=10, pady=10)

        participants_frame = tk.Frame(main_frame, bg=MEET_CARD, padx=15, pady=15, relief="solid", bd=1)
        participants_frame.pack(fill="both", expand=True)

        # عنوان
        title_frame = tk.Frame(participants_frame, bg=MEET_CARD)
        title_frame.pack(fill="x", pady=(0, 10))
        tk.Label(title_frame, text="👥 شرکت‌کنندگان", font=("Segoe UI", 13, "bold"), fg=GOLD2, bg=MEET_CARD).pack(anchor="e")
        tk.Label(title_frame, text=f"{len(self.participants)} نفر در جلسه", font=("Segoe UI", 9), fg=MUTED, bg=MEET_CARD).pack(anchor="e")

        # شبکه شرکت‌کنندگان (2x2 برای حداکثر 4 نفر)
        grid_frame = tk.Frame(participants_frame, bg=MEET_CARD)
        grid_frame.pack(fill="both", expand=True)

        self.avatar_containers = []
        for i, p in enumerate(self.participants):
            row = i // 2
            col = i % 2

            container = tk.Frame(grid_frame, bg=BG3, padx=15, pady=15, relief="solid", bd=1)
            container.grid(row=row, column=col, padx=8, pady=8, sticky="nsew")
            grid_frame.rowconfigure(row, weight=1)
            grid_frame.columnconfigure(col, weight=1)

            # آواتار با انیمیشن
            avatar_label = tk.Label(container, text=p["avatar"], font=("Segoe UI Emoji", 50), bg=BG3)
            avatar_label.pack(pady=(10, 5))

            # نام با رنگ مناسب
            name_color = GOLD if p.get("is_self", False) else CYAN
            tk.Label(container, text=p["name"], font=("Segoe UI", 11, "bold"), fg=name_color, bg=BG3).pack()

            # وضعیت میکروفون و دوربین
            status_frame = tk.Frame(container, bg=BG3)
            status_frame.pack(pady=3)

            mic_icon = "🔇" if p.get("muted", False) else "🎤"
            mic_color = RED if p.get("muted", False) else GREEN
            tk.Label(status_frame, text=mic_icon, font=("Segoe UI", 12), fg=mic_color, bg=BG3).pack(side="left", padx=3)

            cam_icon = "📷❌" if p.get("camera_off", False) else "📷"
            cam_color = RED if p.get("camera_off", False) else MUTED
            tk.Label(status_frame, text=cam_icon, font=("Segoe UI", 12), fg=cam_color, bg=BG3).pack(side="left", padx=3)

            # دکمه‌های کنترل برای خودمان
            if p.get("is_self", False):
                control_frame = tk.Frame(container, bg=BG3)
                control_frame.pack(pady=5)

                self.mute_btn = tk.Button(control_frame, text="🔊", command=self._toggle_mute,
                                         bg=BG2, fg=WHITE, font=("Segoe UI", 12), relief="flat", cursor="hand2", width=3)
                self.mute_btn.pack(side="left", padx=2)

                self.cam_btn = tk.Button(control_frame, text="📷", command=self._toggle_camera,
                                        bg=BG2, fg=WHITE, font=("Segoe UI", 12), relief="flat", cursor="hand2", width=3)
                self.cam_btn.pack(side="left", padx=2)

                self.share_btn = tk.Button(control_frame, text="🖥", command=self._toggle_share,
                                          bg=BG2, fg=WHITE, font=("Segoe UI", 12), relief="flat", cursor="hand2", width=3)
                self.share_btn.pack(side="left", padx=2)

            self.avatar_containers.append({
                "container": container,
                "label": avatar_label,
                "avatar": p["avatar"],
                "is_self": p.get("is_self", False),
                "phase": random.random() * 360,
                "muted": p.get("muted", False),
                "camera_off": p.get("camera_off", False)
            })

        # ===== پنل چت =====
        chat_panel = tk.Frame(body, bg=BG2, width=300)
        chat_panel.pack(side="right", fill="y", padx=(0, 10), pady=10)
        chat_panel.pack_propagate(False)

        # هدر چت
        chat_header = tk.Frame(chat_panel, bg=BG2)
        chat_header.pack(fill="x", pady=(5, 5))
        tk.Label(chat_header, text="💬 چت جلسه", font=("Segoe UI", 13, "bold"), fg=GOLD, bg=BG2).pack(side="left", padx=10)
        tk.Label(chat_header, text=f"{len(self.messages)} پیام", font=("Segoe UI", 9), fg=MUTED, bg=BG2).pack(side="right", padx=10)

        # نمایش پیام‌ها
        self.chat_display = tk.Text(chat_panel, bg=BG3, fg=CREAM, font=("Segoe UI", 9), wrap="word", relief="flat", height=14)
        self.chat_display.pack(fill="both", expand=True, padx=8, pady=5)
        self.chat_display.config(state="disabled")

        # ورودی چت
        chat_entry_frame = tk.Frame(chat_panel, bg=BG2)
        chat_entry_frame.pack(fill="x", padx=8, pady=5)

        self.chat_entry = tk.Entry(chat_entry_frame, font=("Segoe UI", 10), bg=BG3, fg=WHITE, relief="flat", insertbackground=GOLD)
        self.chat_entry.pack(side="left", fill="x", expand=True, ipady=4, padx=(0, 5))
        self.chat_entry.bind("<Return>", lambda e: self._send_chat_message())

        chat_send_btn = tk.Button(chat_entry_frame, text="📤", command=self._send_chat_message(),
                                 bg=GREEN, fg=WHITE, relief="flat", cursor="hand2", padx=8)
        chat_send_btn.pack(side="right")

        # دکمه باز/بستن چت (فقط برای نمایش)
        toggle_btn = tk.Button(chat_panel, text="🔽", command=self._toggle_chat,
                              bg=BG2, fg=MUTED, relief="flat", cursor="hand2", pady=2)
        toggle_btn.pack()

        # پیام خوش‌آمدگویی
        self._add_chat_message("🌟 سیستم", "جلسه کیهانی آغاز شد!")
        self._add_chat_message("🌟 سیستم", f"👋 {self.participants[0]['name']} و {self.participants[1]['name']} خوش آمدید")

    def _start_animations(self):
        """انیمیشن ویدئویی آواتارها"""
        def animate():
            if not self.running or not self.window.winfo_exists():
                return
            for frame in self.avatar_containers:
                frame["phase"] += 3
                pulse = 1 + 0.15 * math.sin(math.radians(frame["phase"]))

                # تغییر سایز آواتار
                size = int(40 + 12 * pulse)
                try:
                    frame["label"].config(font=("Segoe UI Emoji", size))
                    # تغییر رنگ پس‌زمینه (شبیه‌سازی ویدئو)
                    if frame["is_self"]:
                        g = int(30 + 20 * (0.5 + 0.5 * math.sin(math.radians(frame["phase"]))))
                        frame["container"].config(bg=f"#0a{g:02x}0a")
                    else:
                        r = int(20 + 15 * (0.5 + 0.5 * math.sin(math.radians(frame["phase"]))))
                        b = int(40 + 20 * (0.5 + 0.5 * math.sin(math.radians(frame["phase"] + 180))))
                        frame["container"].config(bg=f"#{r:02x}0a{b:02x}")
                except:
                    pass
            self.window.after(80, animate)
        animate()

    def _update_timer(self):
        if not self.running or not self.window.winfo_exists():
            return
        elapsed = int(time.time() - self.start_time)
        hours = elapsed // 3600
        minutes = (elapsed % 3600) // 60
        seconds = elapsed % 60
        self.timer_label.config(text=f"⏱ {hours:02d}:{minutes:02d}:{seconds:02d}")
        self.window.after(1000, self._update_timer)

    def _show_toast(self, message, level="info"):
        """نمایش اعلان در گوشه صفحه"""
        toast = tk.Toplevel(self.window)
        toast.overrideredirect(True)
        toast.configure(bg=TOAST_BG, bd=1, relief="solid")

        x = self.window.winfo_x() + self.window.winfo_width() - 380
        y = self.window.winfo_y() + 30 + len(self.toasts) * 60

        toast.geometry(f"350x50+{x}+{y}")

        border_color = GREEN if level == "success" else GOLD if level == "info" else RED
        tk.Frame(toast, bg=border_color, height=3).pack(fill="x")

        tk.Label(toast, text=message, bg=TOAST_BG, fg=WHITE, font=("Segoe UI", 10), wraplength=330).pack(pady=10, padx=10)

        self.toasts.append(toast)
        self.window.after(3000, lambda: self._remove_toast(toast))

    def _remove_toast(self, toast):
        if toast in self.toasts:
            self.toasts.remove(toast)
            try:
                toast.destroy()
            except:
                pass

    def _toggle_mute(self):
        self.is_muted = not self.is_muted
        icon = "🔇" if self.is_muted else "🎤"
        color = RED if self.is_muted else GREEN
        self.mute_btn.config(text=icon, bg=RED if self.is_muted else BG2)
        self.header_mute_btn.config(text=icon, fg=color)

        for f in self.avatar_containers:
            if f["is_self"]:
                f["muted"] = self.is_muted
        self._add_chat_message("🎤 سیستم", f"میکروفون {'قطع' if self.is_muted else 'فعال'} شد")
        self._show_toast(f"🔇 میکروفون {'قطع' if self.is_muted else 'فعال'} شد", "info")

    def _toggle_camera(self):
        self.is_camera_on = not self.is_camera_on
        icon = "📷❌" if not self.is_camera_on else "📷"
        color = RED if not self.is_camera_on else MUTED
        self.cam_btn.config(text=icon, bg=RED if not self.is_camera_on else BG2)
        self.header_cam_btn.config(text=icon, fg=color)

        for f in self.avatar_containers:
            if f["is_self"]:
                f["camera_off"] = not self.is_camera_on
        self._add_chat_message("📷 سیستم", f"دوربین {'خاموش' if not self.is_camera_on else 'روشن'} شد")
        self._show_toast(f"📷 دوربین {'خاموش' if not self.is_camera_on else 'روشن'} شد", "info")

    def _toggle_share(self):
        self.is_screen_sharing = not self.is_screen_sharing
        icon = "🖥✅" if self.is_screen_sharing else "🖥"
        color = GREEN if self.is_screen_sharing else MUTED
        self.share_btn.config(text=icon, bg=GREEN if self.is_screen_sharing else BG2)
        self.header_share_btn.config(text=icon, fg=color)

        self._add_chat_message("🖥 سیستم", f"اشتراک‌گذاری صفحه {'فعال' if self.is_screen_sharing else 'متوقف'} شد")
        self._show_toast(f"🖥 اشتراک‌گذاری {'فعال' if self.is_screen_sharing else 'متوقف'} شد", "info")

    def _toggle_chat(self):
        self.is_chat_open = not self.is_chat_open
        # در نسخه کامل می‌توان چت را جمع کرد

    def _send_chat_message(self):
        msg = self.chat_entry.get().strip()
        if not msg:
            return
        self.chat_entry.delete(0, tk.END)
        self._add_chat_message(self.participants[0]["name"], msg)
        self._show_toast(f"💬 {self.participants[0]['name']}: {msg[:20]}...", "info")

    def _add_chat_message(self, sender, message):
        self.chat_display.config(state="normal")
        timestamp = datetime.now().strftime("%H:%M")
        color = GOLD if sender.endswith("سیستم") else CYAN

        self.chat_display.insert(tk.END, f"[{timestamp}] ", "time")
        self.chat_display.insert(tk.END, f"{sender}: ", "sender")
        self.chat_display.insert(tk.END, f"{message}\n", "msg")

        self.chat_display.tag_config("time", foreground=MUTED2, font=("Segoe UI", 8))
        self.chat_display.tag_config("sender", foreground=color, font=("Segoe UI", 9, "bold"))
        self.chat_display.tag_config("msg", foreground=CREAM, font=("Segoe UI", 9))

        self.chat_display.see(tk.END)
        self.chat_display.config(state="disabled")
        self.messages.append({"sender": sender, "message": message, "time": timestamp})

    def _end_meeting(self):
        self.running = False
        self._add_chat_message("🌟 سیستم", "جلسه پایان یافت")
        self._show_toast("🌟 جلسه پایان یافت", "success")
        if self.window.winfo_exists():
            self.window.after(500, self.window.destroy)
        if self.on_end_callback:
            self.on_end_callback()


# ============================================================
# ویجت پیام
# ============================================================
class MessageWidget:
    def __init__(self, parent, msg_data, is_mine, on_delete=None):
        self.parent = parent
        self.is_mine = is_mine
        self.on_delete = on_delete
        self.data = msg_data
        self.msg_id = msg_data[0]
        self.text = msg_data[3]
        self.timestamp = msg_data[4]
        self.sender_name = msg_data[5]
        self.sender_avatar = msg_data[6] if len(msg_data) > 6 else "👤"
        self.is_read = msg_data[8] if len(msg_data) > 8 else 0

        self.frame = tk.Frame(parent, bg=BG2)
        self._build()

    def _build(self):
        msg_frame = tk.Frame(self.frame, bg=BG2)
        msg_frame.pack(fill="x", pady=2)

        align = "e" if self.is_mine else "w"
        pad = (70, 15) if self.is_mine else (15, 70)
        bg_color = SENT_BG if self.is_mine else RECEIVED_BG

        container = tk.Frame(msg_frame, bg=bg_color, padx=14, pady=8)
        container.pack(anchor=align, padx=pad, pady=4, fill="x")
        container.config(bd=1, relief="solid", highlightthickness=1,
                         highlightcolor=GREEN3 if self.is_mine else CYAN)

        header = tk.Frame(container, bg=bg_color)
        header.pack(fill="x", pady=(0, 3))

        name_color = GREEN if self.is_mine else CYAN
        tk.Label(header, text=f"{self.sender_avatar} {self.sender_name}",
                font=("Segoe UI", 9, "bold"), fg=name_color, bg=bg_color).pack(side="right" if self.is_mine else "left")
        tk.Label(header, text=self.timestamp, font=("Segoe UI", 8), fg=MUTED2, bg=bg_color).pack(side="left" if self.is_mine else "right", padx=5)

        tk.Label(container, text=self.text, font=("Segoe UI", 10),
                fg=WHITE, bg=bg_color, wraplength=450,
                justify="right" if self.is_mine else "left").pack(anchor="e" if self.is_mine else "w", pady=(2, 5))

        if self.is_mine:
            tick_frame = tk.Frame(container, bg=bg_color)
            tick_frame.pack(anchor="e", pady=(0, 2))
            if self.is_read:
                tk.Label(tick_frame, text="✓✓", font=("Segoe UI", 9, "bold"), fg=CYAN, bg=bg_color).pack(side="right")
            else:
                tk.Label(tick_frame, text="✓", font=("Segoe UI", 9), fg=MUTED2, bg=bg_color).pack(side="right")

        self.frame.bind("<Button-3>", self._show_menu)
        container.bind("<Button-3>", self._show_menu)

    def _show_menu(self, event):
        menu = tk.Menu(self.frame, tearoff=0, bg=PANEL, fg=WHITE)
        if self.is_mine:
            menu.add_command(label="🗑 حذف پیام", command=self._delete_message)
            menu.add_separator()
        menu.add_command(label="📋 کپی متن", command=self._copy_text)
        menu.tk_popup(event.x_root, event.y_root)

    def _delete_message(self):
        if messagebox.askyesno("حذف پیام", "آیا این پیام را حذف می‌کنید؟"):
            self.frame.destroy()
            if self.on_delete:
                self.on_delete(self.msg_id)

    def _copy_text(self):
        self.frame.clipboard_clear()
        self.frame.clipboard_append(self.text)

    def pack(self, **kwargs):
        self.frame.pack(**kwargs)

    def destroy(self):
        self.frame.destroy()


# ============================================================
# صفحه ورود
# ============================================================
class LoginPage:
    def __init__(self, root, db, callback):
        self.root = root
        self.db = db
        self.callback = callback
        self.frame = tk.Frame(root, bg=BG)
        self.frame.pack(fill="both", expand=True)

        self.canvas = tk.Canvas(self.frame, bg=BG, highlightthickness=0)
        self.canvas.pack(fill="both", expand=True)

        self._build_ui()
        self._animate_background()

    def _build_ui(self):
        w = self.root.winfo_width()
        h = self.root.winfo_height()
        if w < 100:
            w = 950
        if h < 100:
            h = 680

        # گرادیان پس‌زمینه
        for i in range(h):
            t = i / h
            r = int(8 + 25 * t)
            g = int(8 + 15 * t)
            b = int(24 + 35 * t)
            color = f"#{r:02x}{g:02x}{b:02x}"
            self.canvas.create_line(0, i, w, i, fill=color, width=1)

        # دایره‌های تزئینی
        for i in range(12):
            cx = random.randint(50, max(100, w-50))
            cy = random.randint(50, max(100, h-50))
            r = random.randint(80, min(350, w//2, h//2))
            alpha = random.randint(2, 6)
            color = f"#{alpha:02x}{alpha:02x}{alpha+8:02x}"
            self.canvas.create_oval(cx-r, cy-r, cx+r, cy+r, fill=color, outline="")

        # ستاره‌ها
        self.stars = []
        for i in range(50):
            x = random.randint(0, w)
            y = random.randint(0, h)
            r = random.randint(1, 3)
            color = random.choice(["#ffffff", GOLD2, CYAN2, PURPLE2])
            item = self.canvas.create_oval(x-r, y-r, x+r, y+r, fill=color, outline="")
            self.stars.append({"item": item, "x": x, "y": y, "r": r, "phase": random.random()*360})

        # حلقه‌های نورانی
        for i in range(3):
            cx = w//2 + random.randint(-200, 200)
            cy = h//2 + random.randint(-150, 150)
            r = random.randint(200, min(400, w//2, h//2))
            color = GOLD if i%2==0 else PURPLE
            self.canvas.create_oval(cx-r, cy-r, cx+r, cy+r, outline=color, width=1+i%3, dash=(10, 5))

        # متن اصلی
        self.canvas.create_text(w//2, h//2 - 100, text="💬", font=("Segoe UI Emoji", 80), fill=GOLD)
        self.canvas.create_text(w//2, h//2 - 10, text="پیام‌رسان", font=("Segoe UI", 42, "bold"), fill=GOLD2)
        self.canvas.create_text(w//2, h//2 + 50, text="رهام و کیان", font=("Segoe UI", 32, "bold"), fill=WHITE)
        self.canvas.create_text(w//2, h//2 + 100, text="✦ Google Meet ULTRA ✦", font=("Segoe UI", 14), fill=MUTED2)

        # پنل ورود
        panel = tk.Frame(self.canvas, bg=PANEL, padx=50, pady=45, relief="solid", bd=3)
        panel.place(relx=0.5, rely=0.84, anchor="center", width=480, height=320)

        tk.Frame(panel, bg=GOLD, height=4).pack(fill="x", pady=(0, 15))
        tk.Frame(panel, bg=GOLD3, height=1).pack(fill="x", pady=(0, 5))

        tk.Label(panel, text="🔐 ورود به سیستم", font=("Segoe UI", 22, "bold"), fg=WHITE, bg=PANEL).pack(anchor="e", pady=(0, 18))

        tk.Label(panel, text="نام کاربری", font=("Segoe UI", 11), fg=MUTED, bg=PANEL).pack(anchor="e", pady=(0, 3))
        self.username_entry = tk.Entry(panel, font=("Segoe UI", 13), bg=BG2, fg=WHITE, relief="flat", insertbackground=GOLD, justify="right")
        self.username_entry.pack(fill="x", pady=(0, 14), ipady=8)
        self.username_entry.focus()

        tk.Label(panel, text="رمز عبور", font=("Segoe UI", 11), fg=MUTED, bg=PANEL).pack(anchor="e", pady=(0, 3))
        self.password_entry = tk.Entry(panel, show="●", font=("Segoe UI", 13), bg=BG2, fg=WHITE, relief="flat", insertbackground=GOLD, justify="right")
        self.password_entry.pack(fill="x", pady=(0, 18), ipady=8)
        self.password_entry.insert(0, "1234")

        login_btn = tk.Button(panel, text="🚀 ورود به کیهان", command=self._login,
                              bg=GREEN, fg=WHITE, font=("Segoe UI", 14, "bold"),
                              relief="flat", cursor="hand2", padx=30, pady=10)
        login_btn.pack(pady=10)
        login_btn.bind("<Enter>", lambda e: login_btn.config(bg=GREEN2))
        login_btn.bind("<Leave>", lambda e: login_btn.config(bg=GREEN))

        self.error_label = tk.Label(panel, text="", font=("Segoe UI", 10), fg=RED, bg=PANEL)
        self.error_label.pack(anchor="e", pady=(5, 0))

        tk.Label(panel, text="💡 کاربران: roham / kian   |   رمز: 1234", font=("Segoe UI", 9), fg=MUTED2, bg=PANEL).pack(anchor="e", pady=(8, 0))

        self.root.bind("<Return>", lambda e: self._login())

        self._animate_stars()

    def _animate_stars(self):
        if not hasattr(self, 'stars') or not self.root.winfo_exists():
            return
        for s in self.stars:
            s["phase"] += 2
            pulse = 1 + 0.3 * math.sin(math.radians(s["phase"]))
            r = s["r"] * pulse
            self.canvas.coords(s["item"], s["x"]-r, s["y"]-r, s["x"]+r, s["y"]+r)
        self.root.after(50, self._animate_stars)

    def _animate_background(self):
        if not self.root.winfo_exists():
            return
        self.root.after(500, self._animate_background)

    def _login(self):
        username = self.username_entry.get().strip()
        password = self.password_entry.get()

        if not username:
            self.error_label.config(text="❌ نام کاربری را وارد کنید!")
            return
        if not password:
            self.error_label.config(text="❌ رمز عبور را وارد کنید!")
            return

        user = self.db.authenticate(username, password)
        if user:
            self.error_label.config(text="")
            self.frame.after(300, lambda: self._finish_login(user[0], user[1], user[2]))
        else:
            self.error_label.config(text="❌ نام یا رمز اشتباه است!")
            self.password_entry.delete(0, tk.END)
            self.password_entry.insert(0, "1234")

    def _finish_login(self, user_id, full_name, avatar):
        self.frame.destroy()
        self.callback(user_id, full_name, avatar)


# ============================================================
# صفحه اصلی پیام‌رسان
# ============================================================
class MessengerMain:
    def __init__(self, root, db, user_id, full_name, avatar):
        self.root = root
        self.db = db
        self.user_id = user_id
        self.full_name = full_name
        self.avatar = avatar
        self.current_chat_user = None
        self.current_chat_name = ""
        self.current_chat_avatar = "👤"
        self.current_chat_ip = None
        self.current_chat_port = None
        self.message_widgets = []
        self.running = True
        self._user_data = {}
        self.meeting_room = None
        self.network = NetworkManager(
            self._on_network_message,
            self._on_network_connect,
            self._on_network_disconnect
        )

        self.my_port = 9999
        self.network.start_server(self.my_port)
        my_ip = socket.gethostbyname(socket.gethostname())
        self.db.update_network_info(user_id, my_ip, self.my_port)

        self.frame = tk.Frame(root, bg=BG)
        self.frame.pack(fill="both", expand=True)

        self._build_ui()
        self._load_users()
        self._refresh_messages()
        self.db.update_online(user_id, 1)

        self._check_new_messages()
        self.root.protocol("WM_DELETE_WINDOW", self._on_close)

    def _build_ui(self):
        # هدر
        header = tk.Frame(self.frame, bg=GREEN3, height=75)
        header.pack(fill="x")
        header.pack_propagate(False)

        tk.Label(header, text="💬", font=("Segoe UI Emoji", 30), bg=GREEN3).pack(side="left", padx=15)
        tk.Label(header, text=APP_NAME, font=("Segoe UI", 18, "bold"), fg=WHITE, bg=GREEN3).pack(side="left")

        ip_label = tk.Label(header, text=f"🌐 {socket.gethostbyname(socket.gethostname())}:{self.my_port}",
                           font=("Segoe UI", 9), fg=MUTED, bg=GREEN3)
        ip_label.pack(side="left", padx=15)

        # دکمه جلسه جدید
        new_meeting_btn = tk.Button(header, text="🌟 جلسه ULTRA", command=self._create_meeting,
                                   bg=PURPLE, fg=WHITE, font=("Segoe UI", 10, "bold"), relief="flat", cursor="hand2", padx=12, pady=4)
        new_meeting_btn.pack(side="left", padx=10)

        user_info = tk.Frame(header, bg=GREEN3)
        user_info.pack(side="right", padx=15)

        self.avatar_btn = tk.Button(user_info, text=self.avatar, font=("Segoe UI Emoji", 18), bg=GREEN3, fg=WHITE, relief="flat", cursor="hand2")
        self.avatar_btn.pack(side="right", padx=(0, 5))

        tk.Label(user_info, text=self.full_name, font=("Segoe UI", 12, "bold"), fg=WHITE, bg=GREEN3).pack(side="right", padx=(0, 10))

        self.online_dot = tk.Label(user_info, text="●", font=("Segoe UI", 16), fg=GREEN, bg=GREEN3)
        self.online_dot.pack(side="right")

        logout_btn = tk.Button(header, text="🚪 خروج", command=self._logout, bg=RED, fg=WHITE, font=("Segoe UI", 10, "bold"), relief="flat", cursor="hand2", padx=12, pady=5)
        logout_btn.pack(side="right", padx=5)

        body = tk.Frame(self.frame, bg=BG)
        body.pack(fill="both", expand=True)

        # سایدبار
        left = tk.Frame(body, bg=PANEL, width=280)
        left.pack(side="left", fill="y")
        left.pack_propagate(False)

        search_frame = tk.Frame(left, bg=PANEL, height=50)
        search_frame.pack(fill="x", pady=(8, 5))
        search_frame.pack_propagate(False)

        self.search_entry = tk.Entry(search_frame, font=("Segoe UI", 10), bg=BG2, fg=WHITE, relief="flat", insertbackground=GOLD)
        self.search_entry.pack(fill="x", padx=10, ipady=5)
        self.search_entry.insert(0, "🔍 جستجو...")
        self.search_entry.bind("<FocusIn>", lambda e: self.search_entry.delete(0, tk.END) if self.search_entry.get() == "🔍 جستجو..." else None)
        self.search_entry.bind("<KeyRelease>", self._filter_users)

        tk.Label(left, text="چت‌ها", font=("Segoe UI", 13, "bold"), fg=GOLD, bg=PANEL).pack(pady=(5, 5), anchor="e", padx=15)

        self.user_listbox = tk.Listbox(left, bg=BG2, fg=WHITE, font=("Segoe UI", 10), relief="flat",
                                       selectbackground=GOLD, selectforeground=BG, height=14, activestyle="none")
        self.user_listbox.pack(fill="both", expand=True, padx=10, pady=5)
        self.user_listbox.bind("<<ListboxSelect>>", self._on_user_select)

        # پنجره چت
        right = tk.Frame(body, bg=BG2)
        right.pack(side="right", fill="both", expand=True)

        chat_header = tk.Frame(right, bg=BG3, height=60)
        chat_header.pack(fill="x")
        chat_header.pack_propagate(False)

        self.chat_title = tk.Label(chat_header, text="👤 کاربری را انتخاب کنید", font=("Segoe UI", 15, "bold"), fg=WHITE, bg=BG3)
        self.chat_title.pack(side="left", padx=15)

        self.status_text = tk.Label(chat_header, text="", font=("Segoe UI", 9), fg=MUTED2, bg=BG3)
        self.status_text.pack(side="left", padx=5)

        self.unread_label = tk.Label(chat_header, text="", font=("Segoe UI", 10, "bold"), fg=GOLD, bg=BG3)
        self.unread_label.pack(side="right", padx=15)

        self.connect_btn = tk.Button(chat_header, text="🔗 اتصال", command=self._connect_to_user,
                                     bg=BG3, fg=WHITE, font=("Segoe UI", 10, "bold"), relief="flat", cursor="hand2", padx=8, pady=3)
        self.connect_btn.pack(side="right", padx=5)
        self.connect_btn.config(state="disabled")

        self.meeting_btn = tk.Button(chat_header, text="🌟 جلسه ULTRA", command=self._start_meeting_with_user,
                                     bg=BG3, fg=WHITE, font=("Segoe UI", 10, "bold"), relief="flat", cursor="hand2", padx=8, pady=3)
        self.meeting_btn.pack(side="right", padx=5)
        self.meeting_btn.config(state="disabled")

        canvas_frame = tk.Frame(right, bg=BG2)
        canvas_frame.pack(fill="both", expand=True)

        self.messages_canvas = tk.Canvas(canvas_frame, bg=BG2, highlightthickness=0, relief="flat")
        self.messages_canvas.pack(side="left", fill="both", expand=True)

        scrollbar = tk.Scrollbar(canvas_frame, orient="vertical", command=self.messages_canvas.yview)
        scrollbar.pack(side="right", fill="y")
        self.messages_canvas.configure(yscrollcommand=scrollbar.set)

        self.messages_frame = tk.Frame(self.messages_canvas, bg=BG2)
        self.messages_canvas.create_window((0, 0), window=self.messages_frame, anchor="nw")
        self.messages_frame.bind("<Configure>", self._on_frame_configure)
        self.messages_canvas.bind("<Configure>", self._on_canvas_configure)

        send_frame = tk.Frame(right, bg=BG3, height=60)
        send_frame.pack(fill="x")
        send_frame.pack_propagate(False)

        entry_frame = tk.Frame(send_frame, bg=BG3)
        entry_frame.pack(fill="x", pady=5, padx=10)

        emoji_btn = tk.Button(entry_frame, text="😊", font=("Segoe UI Emoji", 16), bg=BG2, fg=WHITE, relief="flat", cursor="hand2", command=self._show_emoji)
        emoji_btn.pack(side="left", padx=(0, 5))

        self.message_entry = tk.Entry(entry_frame, font=("Segoe UI", 11), bg=BG2, fg=WHITE, relief="flat", insertbackground=GOLD, justify="right")
        self.message_entry.pack(side="left", fill="x", expand=True, ipady=8, padx=(0, 5))
        self.message_entry.bind("<Return>", lambda e: self._send_message())
        self.message_entry.config(state="disabled")

        self.send_btn = tk.Button(entry_frame, text="📤 ارسال", command=self._send_message, bg=GREEN, fg=WHITE, font=("Segoe UI", 11, "bold"), relief="flat", cursor="hand2", padx=15, pady=5)
        self.send_btn.pack(side="right")

        self.status_label = tk.Label(self.frame, text="✅ آماده", font=("Segoe UI", 9), fg=MUTED, bg=BG)
        self.status_label.pack(side="bottom", pady=5)

        self.emoji_window = None

    def _create_meeting(self):
        participants = [
            {"name": self.full_name, "avatar": self.avatar, "is_self": True},
            {"name": "کیان نیکزاد" if self.full_name == "رهام رحمانی" else "رهام رحمانی", "avatar": "👑", "is_self": False},
            {"name": "مهمان کیهانی", "avatar": "🌟", "is_self": False}
        ]
        self.meeting_room = GoogleMeetUltra(
            self.root,
            participants,
            self._on_meeting_ended
        )
        self.status_label.config(text="🌟 جلسه ULTRA شروع شد")

    def _start_meeting_with_user(self):
        if not self.current_chat_user:
            messagebox.showwarning("هشدار", "لطفاً ابتدا یک کاربر را انتخاب کنید!")
            return

        user = self.db.get_user(self.current_chat_user)
        if not user:
            return

        receiver_name = user[2]
        receiver_avatar = user[3]

        if self.meeting_room and self.meeting_room.window.winfo_exists():
            self.meeting_room.window.lift()
            return

        participants = [
            {"name": self.full_name, "avatar": self.avatar, "is_self": True},
            {"name": receiver_name, "avatar": receiver_avatar, "is_self": False},
        ]

        self.meeting_room = GoogleMeetUltra(
            self.root,
            participants,
            self._on_meeting_ended
        )
        self.status_label.config(text=f"🌟 جلسه ULTRA با {receiver_name}")
        self.meeting_btn.config(text="🌟🔴", bg=RED)

        self.db.send_message(self.user_id, self.current_chat_user, "🌟 جلسه Google Meet ULTRA شروع شد!")
        self._refresh_messages()

    def _on_meeting_ended(self):
        self.meeting_room = None
        self.meeting_btn.config(text="🌟 جلسه ULTRA", bg=BG3)
        self.status_label.config(text="✅ جلسه پایان یافت")
        if self.current_chat_user:
            self.db.send_message(self.user_id, self.current_chat_user, "🌟 جلسه پایان یافت")
            self._refresh_messages()

    def _on_network_message(self, sender, text, timestamp):
        if not self.current_chat_user:
            return
        user = self.db.get_user_by_username(sender)
        if user:
            self.db.send_message(self.user_id, user[0], text)
            self._refresh_messages()
            self._load_users()
            self.status_label.config(text=f"📩 پیام از {sender}")

    def _on_network_connect(self, ip, port):
        self.status_label.config(text=f"🔗 متصل به {ip}:{port}")
        self.connect_btn.config(text="✅ متصل", bg=GREEN)

    def _on_network_disconnect(self):
        self.status_label.config(text="❌ قطع ارتباط")
        self.connect_btn.config(text="🔗 اتصال", bg=BG3)

    def _connect_to_user(self):
        if not self.current_chat_user:
            return
        user = self.db.get_user(self.current_chat_user)
        if not user:
            return
        target_ip = user['ip_address']
        target_port = user['port']
        if not target_ip or not target_port:
            messagebox.showinfo("اطلاعات", "کاربر اطلاعات شبکه ندارد!")
            return
        if self.network.send_connect_request(target_ip, target_port, self.my_port):
            self.status_label.config(text=f"🔗 درخواست به {target_ip}:{target_port}")
            self.connect_btn.config(text="⏳ در انتظار", bg=GOLD)
        else:
            messagebox.showerror("خطا", "امکان اتصال وجود ندارد!")

    def _show_emoji(self):
        if self.emoji_window and self.emoji_window.winfo_exists():
            self.emoji_window.lift()
            return

        self.emoji_window = tk.Toplevel(self.root)
        self.emoji_window.title("😊 ایموجی")
        self.emoji_window.geometry("420x380")
        self.emoji_window.configure(bg=PANEL)
        self.emoji_window.transient(self.root)
        self.emoji_window.grab_set()

        notebook = ttk.Notebook(self.emoji_window)
        notebook.pack(fill="both", expand=True, padx=5, pady=5)

        for category, emojis in EMOJIS.items():
            frame = tk.Frame(notebook, bg=PANEL)
            notebook.add(frame, text=category[:2])

            row, col = 0, 0
            for emoji in emojis[:35]:
                btn = tk.Button(frame, text=emoji, font=("Segoe UI Emoji", 16), bg=BG2, fg=WHITE, relief="flat", cursor="hand2", width=3, height=1)
                btn.grid(row=row, column=col, padx=2, pady=2)
                btn.bind("<Button-1>", lambda e, em=emoji: self._insert_emoji(em))
                col += 1
                if col > 9:
                    col = 0
                    row += 1

        tk.Button(self.emoji_window, text="✖ بستن", command=self.emoji_window.destroy, bg=RED, fg=WHITE, relief="flat", cursor="hand2", font=("Segoe UI", 10, "bold"), padx=12, pady=4).pack(pady=5)

    def _insert_emoji(self, emoji):
        if self.message_entry["state"] == "normal":
            pos = self.message_entry.index(tk.INSERT)
            text = self.message_entry.get()
            self.message_entry.delete(0, tk.END)
            self.message_entry.insert(0, text[:pos] + emoji + text[pos:])
            self.message_entry.icursor(pos + len(emoji))
            self.message_entry.focus()

    def _on_frame_configure(self, e):
        self.messages_canvas.configure(scrollregion=self.messages_canvas.bbox("all"))

    def _on_canvas_configure(self, e):
        self.messages_canvas.itemconfig(1, width=e.width)

    def _filter_users(self, event):
        search = self.search_entry.get().strip().lower()
        if search == "🔍 جستجو...":
            search = ""
        for i in range(self.user_listbox.size()):
            item = self.user_listbox.get(i)
            if search in item.lower():
                self.user_listbox.selection_clear(i)
                self.user_listbox.selection_set(i)

    def _load_users(self):
        self.user_listbox.delete(0, tk.END)
        self._user_data = {}

        users = self.db.get_all_users(exclude_id=self.user_id)
        for user in users:
            uid, uname, fname, avatar, online, last_seen, ip, port = user
            unread = self.db.get_unread_from(self.user_id, uid)

            last_msg = self.db.get_last_message(self.user_id, uid)
            last_text = ""
            if last_msg:
                msg_text = last_msg[0]
                sender_id = last_msg[2]
                if sender_id == self.user_id:
                    last_text = f"شما: {msg_text[:20]}{'...' if len(msg_text)>20 else ''}"
                else:
                    last_text = f"{msg_text[:20]}{'...' if len(msg_text)>20 else ''}"

            status_icon = "🟢" if online else "⚪"
            network_icon = "📶" if ip and port else "❌"
            display = f"{status_icon} {network_icon} {avatar} {fname}"
            if last_text:
                display += f"\n   {last_text}"
            if unread > 0:
                display += f"  🔔({unread})"

            self.user_listbox.insert(tk.END, display)
            self._user_data[display] = uid

    def _on_user_select(self, event):
        selection = self.user_listbox.curselection()
        if not selection:
            return

        display = self.user_listbox.get(selection[0])
        if display in self._user_data:
            self.current_chat_user = self._user_data[display]
            user = self.db.get_user(self.current_chat_user)
            if user:
                self.current_chat_name = user[2]
                self.current_chat_avatar = user[3]
                self.current_chat_ip = user['ip_address']
                self.current_chat_port = user['port']
                self.chat_title.config(text=f"💬 {user[3]} {user[2]}")
                online_text = "آنلاین" if user[4] else f"آخرین بازدید: {user[5] if user[5] else 'نامشخص'}"
                self.status_text.config(text=online_text, fg=GREEN if user[4] else MUTED2)
                self.unread_label.config(text="")
                self.db.mark_as_read(self.user_id, self.current_chat_user)
                self._refresh_messages()
                self.message_entry.config(state="normal")
                self.message_entry.focus()
                self.send_btn.config(state="normal")
                self.connect_btn.config(state="normal")
                self.meeting_btn.config(state="normal")
                self._load_users()

    def _refresh_messages(self):
        if not self.current_chat_user:
            return

        for w in self.message_widgets:
            w.destroy()
        self.message_widgets.clear()

        messages = self.db.get_messages(self.user_id, self.current_chat_user, limit=100)

        last_date = None
        for msg in messages:
            msg_date = msg[4].split()[0]
            if msg_date != last_date:
                date_label = tk.Label(self.messages_frame, text=self._format_date(msg_date),
                                     font=("Segoe UI", 9, "bold"), fg=MUTED2, bg=BG2)
                date_label.pack(pady=10)
                last_date = msg_date

            is_mine = (msg[1] == self.user_id)
            w = MessageWidget(self.messages_frame, msg, is_mine, self._delete_message)
            w.pack(fill="x", pady=2)
            self.message_widgets.append(w)

        self.root.after(50, self._scroll_to_bottom)

    def _format_date(self, date_str):
        today = datetime.now().strftime("%Y-%m-%d")
        yesterday = (datetime.now() - timedelta(days=1)).strftime("%Y-%m-%d")
        if date_str == today:
            return "امروز"
        elif date_str == yesterday:
            return "دیروز"
        else:
            return date_str

    def _scroll_to_bottom(self):
        try:
            self.messages_canvas.yview_moveto(1.0)
        except:
            pass

    def _send_message(self):
        if not self.current_chat_user:
            messagebox.showwarning("هشدار", "لطفاً کاربر را انتخاب کنید!")
            return

        msg = self.message_entry.get().strip()
        if not msg:
            messagebox.showwarning("هشدار", "لطفاً متن پیام را وارد کنید!")
            return

        self.send_btn.config(state="disabled")
        self.message_entry.config(state="disabled")

        try:
            self.db.send_message(self.user_id, self.current_chat_user, msg)
            self.message_entry.delete(0, tk.END)

            if self.network.connected and self.current_chat_ip and self.current_chat_port:
                self.network.send_message(
                    self.current_chat_ip,
                    self.current_chat_port,
                    self.full_name,
                    msg
                )

            self._refresh_messages()
            self._load_users()
            self.status_label.config(text="✅ پیام ارسال شد")
        except Exception as e:
            messagebox.showerror("خطا", f"خطا در ارسال:\n{str(e)}")
            self.status_label.config(text="❌ خطا")

        self.send_btn.config(state="normal")
        self.message_entry.config(state="normal")
        self.message_entry.focus()

    def _delete_message(self, msg_id):
        self.db.delete_message(msg_id)
        self._refresh_messages()

    def _check_new_messages(self):
        if not self.running:
            return

        try:
            if self.current_chat_user:
                unread = self.db.get_unread_from(self.user_id, self.current_chat_user)
                if unread > 0:
                    self.db.mark_as_read(self.user_id, self.current_chat_user)
                    self._refresh_messages()
                    self._blink_title()
            self._load_users()
        except:
            pass

        self.root.after(1500, self._check_new_messages)

    def _blink_title(self):
        def blink(count=0):
            if count > 8 or not self.current_chat_user:
                return
            color = WHITE if count % 2 == 0 else GOLD
            self.chat_title.config(fg=color)
            self.root.after(250, lambda: blink(count+1))
        blink()

    def _logout(self):
        if messagebox.askyesno("خروج", "خارج می‌شوید؟"):
            self._on_close()

    def _on_close(self):
        self.running = False
        if self.meeting_room and self.meeting_room.window.winfo_exists():
            self.meeting_room._end_meeting()
        self.network.stop()
        self.db.update_online(self.user_id, 0)
        self.db.close()
        self.root.quit()

    def destroy(self):
        self.frame.destroy()


# ============================================================
# برنامه اصلی
# ============================================================
class MessengerApp:
    def __init__(self, root):
        self.root = root
        self.root.title(f"💬 {APP_NAME} | Google Meet ULTRA")
        self.root.geometry("1000x720")
        self.root.minsize(900, 650)
        self.root.configure(bg=BG)

        self.db = Database()
        self.current_view = None
        self._show_login()

    def _show_login(self):
        if self.current_view:
            try:
                self.current_view.destroy()
            except:
                pass
        self.current_view = LoginPage(self.root, self.db, self._start_messenger)

    def _start_messenger(self, user_id, full_name, avatar):
        if self.current_view:
            try:
                self.current_view.destroy()
            except:
                pass
        self.current_view = MessengerMain(self.root, self.db, user_id, full_name, avatar)


# ============================================================
# اجرا
# ============================================================
if __name__ == "__main__":
    root = tk.Tk()
    app = MessengerApp(root)
    root.mainloop()

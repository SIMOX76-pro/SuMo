# SuMo
Thank you for everyone take me her confident and her respect 🙏 
import tkinter as tk
from tkinter import ttk, filedialog, messagebox
import os
import threading
import time

# Try to import pygame for audio playback
try:
    import pygame
    PYGAME_AVAILABLE = True
except ImportError:
    PYGAME_AVAILABLE = False

class MusicPlayer:
    def __init__(self, root):
        self.root = root
        self.root.title("🎵 مشغل الموسيقى")
        self.root.geometry("600x700")
        self.root.configure(bg="#1a1a2e")
        self.root.resizable(False, False)

        # State
        self.playlist = []
        self.current_index = -1
        self.is_playing = False
        self.is_paused = False
        self.progress_var = tk.DoubleVar()
        self.volume_var = tk.DoubleVar(value=70)
        self.current_time = 0
        self.total_time = 0
        self._progress_thread = None
        self._stop_progress = False

        if PYGAME_AVAILABLE:
            pygame.mixer.init()

        self._build_ui()

    def _build_ui(self):
        # ── Header ──────────────────────────────────────────────
        header = tk.Frame(self.root, bg="#16213e", pady=18)
        header.pack(fill="x")
        tk.Label(header, text="🎵 مشغل الموسيقى", font=("Arial", 22, "bold"),
                 fg="#e94560", bg="#16213e").pack()
        tk.Label(header, text="Music Player", font=("Arial", 11),
                 fg="#a0a0c0", bg="#16213e").pack()

        # ── Album Art / Visualizer ───────────────────────────────
        art_frame = tk.Frame(self.root, bg="#1a1a2e", pady=10)
        art_frame.pack()
        self.art_canvas = tk.Canvas(art_frame, width=180, height=180,
                                    bg="#0f3460", highlightthickness=3,
                                    highlightbackground="#e94560")
        self.art_canvas.pack()
        self.art_canvas.create_text(90, 90, text="♪", font=("Arial", 72),
                                    fill="#e94560", tags="note")

        # ── Song Info ────────────────────────────────────────────
        info_frame = tk.Frame(self.root, bg="#1a1a2e", pady=6)
        info_frame.pack(fill="x", padx=30)
        self.song_title = tk.Label(info_frame, text="لا يوجد مقطع محدد",
                                   font=("Arial", 14, "bold"), fg="#ffffff",
                                   bg="#1a1a2e", wraplength=540)
        self.song_title.pack()
        self.song_info = tk.Label(info_frame, text="أضف ملفات للقائمة للبدء",
                                  font=("Arial", 10), fg="#a0a0c0", bg="#1a1a2e")
        self.song_info.pack()

        # ── Progress Bar ─────────────────────────────────────────
        prog_frame = tk.Frame(self.root, bg="#1a1a2e", padx=30)
        prog_frame.pack(fill="x", pady=(8, 0))

        self.time_current = tk.Label(prog_frame, text="0:00", fg="#a0a0c0",
                                     bg="#1a1a2e", font=("Arial", 9))
        self.time_current.pack(side="left")
        self.time_total = tk.Label(prog_frame, text="0:00", fg="#a0a0c0",
                                   bg="#1a1a2e", font=("Arial", 9))
        self.time_total.pack(side="right")

        style = ttk.Style()
        style.theme_use("clam")
        style.configure("Red.Horizontal.TScale",
                        troughcolor="#0f3460", sliderlength=16,
                        sliderrelief="flat", background="#e94560")
        self.progress_bar = ttk.Scale(prog_frame, from_=0, to=100,
                                      orient="horizontal",
                                      variable=self.progress_var,
                                      style="Red.Horizontal.TScale",
                                      command=self._on_seek)
        self.progress_bar.pack(fill="x", pady=4)

        # ── Controls ─────────────────────────────────────────────
        ctrl_frame = tk.Frame(self.root, bg="#1a1a2e", pady=10)
        ctrl_frame.pack()

        btn_cfg = dict(font=("Arial", 18), bg="#16213e", fg="#ffffff",
                       relief="flat", activebackground="#e94560",
                       activeforeground="#ffffff", cursor="hand2",
                       width=3, pady=6, padx=8)

        self.btn_prev = tk.Button(ctrl_frame, text="⏮", command=self.prev_song, **btn_cfg)
        self.btn_prev.grid(row=0, column=0, padx=6)

        self.btn_play = tk.Button(ctrl_frame, text="▶", command=self.toggle_play,
                                  font=("Arial", 22, "bold"), bg="#e94560",
                                  fg="#ffffff", relief="flat",
                                  activebackground="#c73652",
                                  activeforeground="#ffffff",
                                  cursor="hand2", width=3, pady=6, padx=8)
        self.btn_play.grid(row=0, column=1, padx=6)

        self.btn_next = tk.Button(ctrl_frame, text="⏭", command=self.next_song, **btn_cfg)
        self.btn_next.grid(row=0, column=2, padx=6)

        self.btn_stop = tk.Button(ctrl_frame, text="⏹", command=self.stop_song, **btn_cfg)
        self.btn_stop.grid(row=0, column=3, padx=6)

        # ── Volume ───────────────────────────────────────────────
        vol_frame = tk.Frame(self.root, bg="#1a1a2e", padx=30)
        vol_frame.pack(fill="x", pady=(0, 6))
        tk.Label(vol_frame, text="🔊", fg="#a0a0c0", bg="#1a1a2e",
                 font=("Arial", 12)).pack(side="left", padx=(0, 6))
        ttk.Scale(vol_frame, from_=0, to=100, orient="horizontal",
                  variable=self.volume_var, style="Red.Horizontal.TScale",
                  command=self._on_volume).pack(side="left", fill="x", expand=True)

        # ── Playlist ─────────────────────────────────────────────
        pl_frame = tk.Frame(self.root, bg="#16213e", padx=16, pady=10)
        pl_frame.pack(fill="both", expand=True, padx=20, pady=(0, 10))

        pl_header = tk.Frame(pl_frame, bg="#16213e")
        pl_header.pack(fill="x", pady=(0, 8))
        tk.Label(pl_header, text="📋 قائمة التشغيل", font=("Arial", 12, "bold"),
                 fg="#e94560", bg="#16213e").pack(side="left")

        pl_btns = tk.Frame(pl_header, bg="#16213e")
        pl_btns.pack(side="right")
        small_btn = dict(font=("Arial", 9), bg="#0f3460", fg="#ffffff",
                         relief="flat", cursor="hand2", padx=8, pady=3,
                         activebackground="#e94560")
        tk.Button(pl_btns, text="➕ إضافة", command=self.add_files, **small_btn).pack(side="left", padx=3)
        tk.Button(pl_btns, text="🗑 حذف", command=self.remove_song, **small_btn).pack(side="left", padx=3)
        tk.Button(pl_btns, text="🧹 مسح الكل", command=self.clear_playlist, **small_btn).pack(side="left", padx=3)

        list_container = tk.Frame(pl_frame, bg="#16213e")
        list_container.pack(fill="both", expand=True)

        scrollbar = tk.Scrollbar(list_container, bg="#0f3460", troughcolor="#16213e")
        scrollbar.pack(side="right", fill="y")

        self.playlist_box = tk.Listbox(list_container, bg="#0f3460", fg="#ffffff",
                                       font=("Arial", 10), selectbackground="#e94560",
                                       selectforeground="#ffffff", relief="flat",
                                       highlightthickness=0, activestyle="none",
                                       yscrollcommand=scrollbar.set)
        self.playlist_box.pack(fill="both", expand=True)
        self.playlist_box.bind("<Double-Button-1>", self._on_double_click)
        scrollbar.config(command=self.playlist_box.yview)

        # ── Status Bar ───────────────────────────────────────────
        self.status_bar = tk.Label(self.root, text="جاهز", fg="#a0a0c0",
                                   bg="#0f3460", font=("Arial", 9), pady=4)
        self.status_bar.pack(fill="x", side="bottom")

    # ── File Management ──────────────────────────────────────────
    def add_files(self):
        files = filedialog.askopenfilenames(
            title="اختر ملفات الموسيقى",
            filetypes=[("Audio Files", "*.mp3 *.wav *.ogg *.flac *.m4a"),
                       ("All Files", "*.*")]
        )
        for f in files:
            if f not in self.playlist:
                self.playlist.append(f)
                name = os.path.basename(f)
                self.playlist_box.insert("end", f"  🎵  {name}")
        self._set_status(f"تمت إضافة {len(files)} ملف")

    def remove_song(self):
        sel = self.playlist_box.curselection()
        if not sel:
            return
        idx = sel[0]
        self.playlist_box.delete(idx)
        self.playlist.pop(idx)
        if idx == self.current_index:
            self.stop_song()
            self.current_index = -1

    def clear_playlist(self):
        self.stop_song()
        self.playlist.clear()
        self.playlist_box.delete(0, "end")
        self.current_index = -1
        self._reset_display()

    # ── Playback ─────────────────────────────────────────────────
    def _load_and_play(self, index):
        if not (0 <= index < len(self.playlist)):
            return
        if not PYGAME_AVAILABLE:
            messagebox.showwarning("تنبيه",
                "مكتبة pygame غير مثبتة.\nشغّل: pip install pygame")
            return

        self.current_index = index
        path = self.playlist[index]
        name = os.path.basename(path)

        try:
            pygame.mixer.music.load(path)
            pygame.mixer.music.set_volume(self.volume_var.get() / 100)
            pygame.mixer.music.play()
            self.is_playing = True
            self.is_paused = False
            self.btn_play.config(text="⏸")
            self.song_title.config(text=name)
            self.song_info.config(text=f"المسار {index + 1} من {len(self.playlist)}")
            self._set_status(f"▶ يشغل: {name}")
            self._highlight_current()
            self._start_progress()
        except Exception as e:
            messagebox.showerror("خطأ", f"تعذّر تشغيل الملف:\n{e}")

    def toggle_play(self):
        if not self.playlist:
            messagebox.showinfo("تنبيه", "القائمة فارغة، أضف ملفات أولاً.")
            return
        if not PYGAME_AVAILABLE:
            messagebox.showwarning("تنبيه", "شغّل: pip install pygame")
            return

        if not self.is_playing:
            idx = self.current_index if self.current_index >= 0 else 0
            self._load_and_play(idx)
        elif self.is_paused:
            pygame.mixer.music.unpause()
            self.is_paused = False
            self.btn_play.config(text="⏸")
            self._set_status("▶ استمرار")
        else:
            pygame.mixer.music.pause()
            self.is_paused = True
            self.btn_play.config(text="▶")
            self._set_status("⏸ إيقاف مؤقت")

    def stop_song(self):
        if PYGAME_AVAILABLE:
            pygame.mixer.music.stop()
        self.is_playing = False
        self.is_paused = False
        self.btn_play.config(text="▶")
        self.progress_var.set(0)
        self.time_current.config(text="0:00")
        self._set_status("⏹ متوقف")

    def next_song(self):
        if not self.playlist:
            return
        next_idx = (self.current_index + 1) % len(self.playlist)
        self._load_and_play(next_idx)

    def prev_song(self):
        if not self.playlist:
            return
        prev_idx = (self.current_index - 1) % len(self.playlist)
        self._load_and_play(prev_idx)

    def _on_double_click(self, event):
        sel = self.playlist_box.curselection()
        if sel:
            self._load_and_play(sel[0])

    # ── Volume & Seek ────────────────────────────────────────────
    def _on_volume(self, val):
        if PYGAME_AVAILABLE and self.is_playing:
            pygame.mixer.music.set_volume(float(val) / 100)

    def _on_seek(self, val):
        pass  # Seeking requires pygame 2.x with music.set_pos; kept for extensibility

    # ── Progress Thread ──────────────────────────────────────────
    def _start_progress(self):
        self._stop_progress = True
        time.sleep(0.05)
        self._stop_progress = False
        t = threading.Thread(target=self._update_progress, daemon=True)
        t.start()

    def _update_progress(self):
        while not self._stop_progress:
            if PYGAME_AVAILABLE and self.is_playing and not self.is_paused:
                pos = pygame.mixer.music.get_pos()
                if pos == -1:
                    self.root.after(0, self.next_song)
                    break
                secs = pos // 1000
                mins, s = divmod(secs, 60)
                self.root.after(0, self.time_current.config,
                                {"text": f"{mins}:{s:02d}"})
                self.root.after(0, self.progress_var.set, min(secs % 100, 100))
            time.sleep(0.5)

    # ── Helpers ───────────────────────────────────────────────────
    def _highlight_current(self):
        self.playlist_box.selection_clear(0, "end")
        if 0 <= self.current_index < self.playlist_box.size():
            self.playlist_box.selection_set(self.current_index)
            self.playlist_box.see(self.current_index)

    def _reset_display(self):
        self.song_title.config(text="لا يوجد مقطع محدد")
        self.song_info.config(text="أضف ملفات للقائمة للبدء")
        self.progress_var.set(0)
        self.time_current.config(text="0:00")
        self.time_total.config(text="0:00")
        self.btn_play.config(text="▶")

    def _set_status(self, msg):
        self.status_bar.config(text=msg)


if __name__ == "__main__":
    root = tk.Tk()
    app = MusicPlayer(root)
    root.mainloop()

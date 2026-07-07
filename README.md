import tkinter as tk
from tkinter import filedialog, messagebox, scrolledtext
import difflib

class TxtCompareApp:
    def __init__(self, root):
        self.root = root
        self.root.title("TXT文件对比工具")
        self.root.geometry("900x650")

        self.file1 = ""
        self.file2 = ""

        tk.Button(root, text="选择第一个TXT", command=self.select_file1).pack(pady=5)
        self.label1 = tk.Label(root, text="未选择")
        self.label1.pack()

        tk.Button(root, text="选择第二个TXT", command=self.select_file2).pack(pady=5)
        self.label2 = tk.Label(root, text="未选择")
        self.label2.pack()

        tk.Button(root, text="开始对比", command=self.compare).pack(pady=10)

        self.result = scrolledtext.ScrolledText(root, width=120, height=30)
        self.result.pack(fill="both", expand=True)

    def select_file1(self):
        self.file1 = filedialog.askopenfilename(filetypes=[("Text Files", "*.txt")])
        self.label1.config(text=self.file1)

    def select_file2(self):
        self.file2 = filedialog.askopenfilename(filetypes=[("Text Files", "*.txt")])

        self.label2.config(text=self.file2)

    def compare(self):
        if not self.file1 or not self.file2:
            messagebox.showwarning("提示", "请选择两个TXT文件")
            return

        with open(self.file1, "r", encoding="utf-8", errors="ignore") as f:
            text1 = f.readlines()

        with open(self.file2, "r", encoding="utf-8", errors="ignore") as f:
            text2 = f.readlines()

        self.result.delete("1.0", tk.END)

        if text1 == text2:
            self.result.insert(tk.END, "✅ 两个TXT文件内容完全一致！")
        else:
            self.result.insert(tk.END, "❌ 两个TXT文件内容不一致。\n\n")

            diff = difflib.unified_diff(
                text1,
                text2,
                fromfile="文件1",
                tofile="文件2",
                lineterm=""
            )

            for line in diff:
                self.result.insert(tk.END, line + "\n")

if __name__ == "__main__":
    root = tk.Tk()
    app = TxtCompareApp(root)
    root.mainloop()

# to-do-list
import tkinter as tk
from tkinter import messagebox, filedialog

class ToDoApp:
    def __init__(self, root):
        self.root = root
        self.root.title("To-Do List App")

        self.tasks = []

        self.task_entry = tk.Entry(root, width=40, font=("Arial", 14))
        self.task_entry.pack(pady=10)

        self.add_button = tk.Button(root, text="Add Task", width=15, command=self.add_task)
        self.add_button.pack()

        self.task_listbox = tk.Listbox(root, width=50, height=10, font=("Arial", 12))
        self.task_listbox.pack(pady=10)

        self.delete_button = tk.Button(root, text="Delete Task", width=15, command=self.delete_task)
        self.delete_button.pack()

        self.save_button = tk.Button(root, text="Save Tasks", width=15, command=self.save_tasks)
        self.save_button.pack()

        self.load_button = tk.Button(root, text="Load Tasks", width=15, command=self.load_tasks)
        self.load_button.pack()

    def add_task(self):
        task = self.task_entry.get()
        if task:
            self.tasks.append(task)
            self.update_listbox()
            self.task_entry.delete(0, tk.END)
        else:
            messagebox.showwarning("Input Error", "Please enter a task.")

    def delete_task(self):
        try:
            selected_index = self.task_listbox.curselection()[0]
            del self.tasks[selected_index]
            self.update_listbox()
        except IndexError:
            messagebox.showwarning("Selection Error", "Please select a task to delete.")

    def update_listbox(self):
        self.task_listbox.delete(0, tk.END)
        for task in self.tasks:
            self.task_listbox.insert(tk.END, task)

    def save_tasks(self):
        file_path = filedialog.asksaveasfilename(defaultextension=".txt",
                                                 filetypes=[("Text Files", "*.txt")])
        if file_path:
            with open(file_path, 'w') as file:
                for task in self.tasks:
                    file.write(task + "\n")
            messagebox.showinfo("Success", "Tasks saved successfully.")

    def load_tasks(self):
        file_path = filedialog.askopenfilename(filetypes=[("Text Files", "*.txt")])
        if file_path:
            with open(file_path, 'r') as file:
                self.tasks = [line.strip() for line in file.readlines()]
            self.update_listbox()
            messagebox.showinfo("Success", "Tasks loaded successfully.")

if __name__ == "__main__":
    root = tk.Tk()
    app = ToDoApp(root)
    root.mainloop()

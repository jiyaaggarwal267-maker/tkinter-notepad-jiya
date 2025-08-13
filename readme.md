from tkinter import *
from tkinter import filedialog
from tkinter.messagebox import showinfo

root = Tk()
root.title("Untitled - Notepad")
root.geometry("600x400")

# Create Text widget
Textarea = Text(root, font="lucida 14")
Textarea.pack(fill="both", expand=True)
file = None

# Functions
def newfile():
    global file
    root.title("Untitled - Notepad")
    file = None
    Textarea.delete(1.0, END)

def openfile():
    global file
    file = filedialog.askopenfilename(defaultextension=".txt",
                                      filetypes=[("Text Documents","*.txt"),("All Files","*.*")])
    if file == "":
        file = None
    else:
        root.title(f"{file} - Notepad")
        Textarea.delete(1.0, END)
        with open(file, "r") as f:
            Textarea.insert(1.0, f.read())

def savefile():
    global file
    if file is None:
        file = filedialog.asksaveasfilename(initialfile="Untitled.txt",
                                            defaultextension=".txt",
                                            filetypes=[("Text Documents","*.txt"),("All Files","*.*")])
        if file == "":
            file = None
        else:
            with open(file, "w") as f:
                f.write(Textarea.get(1.0, END))
            root.title(f"{file} - Notepad")
    else:
        with open(file, "w") as f:
            f.write(Textarea.get(1.0, END))

def saveasfile():
    global file
    new_file = filedialog.asksaveasfilename(defaultextension=".txt",
                                            filetypes=[("Text Documents","*.txt"), ("All Files","*.*")])
    if new_file != "":
        file = new_file
        with open(file, "w") as f:
            f.write(Textarea.get(1.0, END))
        root.title(f"{file} - Notepad")

def exitfile():
    root.destroy()

def cutfile():
    Textarea.event_generate(("<<Cut>>"))

def copyfile():
    Textarea.event_generate(("<<Copy>>"))

def pastefile():
    Textarea.event_generate(("<<Paste>>"))

def about():
    showinfo("Notepad","This Notepad is designed by Jiya Agrawal")

# Menubar
menubar = Menu(root)

# File Menu
Filemenu = Menu(menubar, tearoff=0)
Filemenu.add_command(label="New", command=newfile)
Filemenu.add_command(label="Open", command=openfile)
Filemenu.add_command(label="Save", command=savefile)
Filemenu.add_separator()
Filemenu.add_command(label="Save As", command=saveasfile)
Filemenu.add_command(label="Exit", command=exitfile)
menubar.add_cascade(label="File", menu=Filemenu)

# Edit Menu
Editmenu = Menu(menubar, tearoff=0)
Editmenu.add_command(label="Cut", command=cutfile)
Editmenu.add_command(label="Copy", command=copyfile)
Editmenu.add_command(label="Paste", command=pastefile)
menubar.add_cascade(label="Edit", menu=Editmenu)

# Help Menu
Helpmenu = Menu(menubar, tearoff=0)
Helpmenu.add_command(label="About Notepad", command=about)
menubar.add_cascade(label="Help", menu=Helpmenu)

root.config(menu=menubar)

# Scrollbar
scroll = Scrollbar(Textarea)
scroll.pack(side="right", fill="y")
scroll.config(command=Textarea.yview)
Textarea.config(yscrollcommand=scroll.set)

root.mainloop()

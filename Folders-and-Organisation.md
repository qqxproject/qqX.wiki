If you are using qqX for program development and testing you will soon find that a collection of 20 or 30 distros can quite easily happen ...  As your collection grows, you will want to sort and prioritize so that things a easy to find when you need them.

## Making a new folder

Folders may be totally separate, even on separate drives. Or they may be simple sub-folders to your main one.

Open your file manager. Navigate to where you want the folder and create it as normal. Set your address bar to text mode and copy.

Simply paste in the whole folder path and you are good to go. 

- If you want to move a folder from one place to another, it is best to use the [mv] utility as it will update all the file paths in the .conf   file for you and save you a whole load of tedium and aggro.

- Alternatively, the empty folder can become home to whole new distros.  If you need folders, will you know the routine by now ...

```
Extra_VM_Folder+=("/media/xxx/Files/VMQs/ARCH")

Extra_VM_Folder+=("/media/xxx/Files/VMQs/UBUNTU")
```

## Marking Favorites

As above, open your file manager, find the VM that you want put at the front of the list. Set your address bar to text mode and copy.

![vm-folder-path](https://github.com/user-attachments/assets/f7b871f4-a993-4514-8296-51f0dcad51cf)

In qqX, open the main settings menu and place the coordinates into a 'VM array'.  

For favorites, you will need to separate the category folder from the VM name, thus:

```
VM_Array[0,0]="/media/xxx/Files/VMQs/MISC" ; VM_Array[0,1]="fedora-40-workstation.conf"

VM_Array[1,0]="/media/xxx/Files/VMQs" ; VM_Array[1,1]="windows-11.conf"
``` 
More notes are in the settings file.

## Making linked VMs

Something new to qqX 1.10 is the ability to add 'new' VMs to category folders, but Vms that already exist, and actually exist elsewhere ...




# EasyTabs Code Source

> Copy & paste code from EasyTabs no writing.

---

## 📖 About EasyTabs

EasyTabs is a NuGet Package Chrome or Chromium Style Tabs for forms. Library to enable .NET WinForms apps to easily render a set of tabs in their titlebar space, similar to Chrome, Firefox, Edge, etc.

## 📸 Screenshots

<img width="400" height="274" alt="image" src="https://github.com/user-attachments/assets/dfabe58e-28eb-45f1-a9c1-1ca452aa2580" />

## 🖥️ System Requirements

- Operating System: Windows 10 / 11
- Architecture: x64
- Storage: 100 MB
- Internet: Optional

## 🚀 Getting Started

Explain how to use the application.

## 📁 Project Structure

EasyTabsBrowser/
│
├── EasyTabsBrowser.sln
├── EasyTabsBrowser/
│   ├── Program.cs
│   ├── AppContainer.cs
│   ├── Form1.cs
│   ├── Form1.Designer.cs
│   ├── Form1.resx
│   └── Properties/
│       └── AssemblyInfo.cs
│
└── README.md

# Form1.cs:

```csharp
using System;
using System.Collections.Generic;
using System.ComponentModel;
using System.Data;
using System.Drawing;
using System.Linq;
using System.Text;
using System.Threading.Tasks;
using System.Windows.Forms;

// 1. Use Easy Tabs
using EasyTabs;

namespace Sandbox
{
    public partial class Form1 : Form
    {
        // 2. Important: Declare ParentTabs
        protected TitleBarTabs ParentTabs
        {
            get
            {
                return (ParentForm as TitleBarTabs);
            }
        }

        public Form1()
        {
            InitializeComponent();
        }

        private void Form1_Load(object sender, EventArgs e)
        {

        }
    }
}
```

# AppContainer.cs:

```csharp
using System;
// Use EasyTabs
using EasyTabs;

namespace YOUR_APPLICATION_NAMESPACE
{
    public partial class AppContainer : TitleBarTabs
    {
        public AppContainer()
        {
            InitializeComponent();

            AeroPeekEnabled = true;
            TabRenderer = new ChromeTabRenderer(this);
        }

        // Handle the method CreateTab that allows the user to create a new Tab
        // on your app when clicking
        public override TitleBarTab CreateTab()
        {
            return new TitleBarTab(this)
            {
                // The content will be an instance of another Form
                // In our example, we will create a new instance of the Form1
                Content = new Form1
                {
                    Text = "New Tab"
                }
            };
        }

        // The rest of the events in your app here if you need to .....
    }
}
```

# Program.cs

```
using System;
using System.Collections.Generic;
using System.Linq;
using System.Threading.Tasks;
using System.Windows.Forms;
using EasyTabs;

namespace YOUR_APPLICATION_NAMESPACE
{
    static class Program
    {
        /// <summary>
        /// The main entry point for the application.
        /// </summary>
        [STAThread]
        static void Main()
        {
            Application.EnableVisualStyles();
            Application.SetCompatibleTextRenderingDefault(false);

            AppContainer container = new AppContainer();

            // Add the initial Tab
            container.Tabs.Add(
                // Our First Tab created by default in the Application will have as content the Form1
                new TitleBarTab(container)
                {
                    Content = new Form1
                    {
                        Text = "New Tab"
                    }
                }
            );

            // Set initial tab the first one
            container.SelectedTabIndex = 0;

            // Create tabs and start application
            TitleBarTabsApplicationContext applicationContext = new TitleBarTabsApplicationContext();
            applicationContext.Start(container);
            Application.Run(applicationContext);
        }
    }
}

```

# And you re done!

<img width="400" height="274" alt="image" src="https://github.com/user-attachments/assets/476acdba-4bea-40d0-81b5-e7d0dbe45272" />

# or make a browser in this video (By Kim Too)

https://www.youtube.com/watch?v=YMX7uD2tqE0

## 🛠️ Technologies

- C#

## 🐛 Bug Reports

Found a bug on the code? Open an issue in the
[Issues](../../issues) section.

## 🤝 Contributing

Contributions are welcome!

1. Fork this repository.
2. Create a new branch.
3. Commit your changes.
4. Open a pull request.

## 👏 Credits

Developed by Ian Software.

## 🌐 Website

https://ian-software.neocities.org/

---

<p align="center">
  Made with ❤️ by Ian Software
</p>

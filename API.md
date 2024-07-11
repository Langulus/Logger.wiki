# Main Functions
Logging happens mainly through the following variadic functions, each with its distinct style:

## Logger::Section
```c++
Logger::Section(...);
```
Output:

![image](https://github.com/Langulus/Logger/assets/1529601/3582eb6b-57ad-45c4-b74e-14ee4854b369)

## Logger::Fatal
```c++
Logger::Fatal(...);
Logger::FatalTab(...) -> Logger::ScopedTab;
```
Output:

![image](https://github.com/Langulus/Logger/assets/1529601/913ff215-bf21-4a34-996b-7426c81b7ac8)

## Logger::Error
```c++
Logger::Error(...);
Logger::ErrorTab(...) -> Logger::ScopedTab;
```
Output:

![image](https://github.com/Langulus/Logger/assets/1529601/98e42b92-8366-4e63-ac29-00421c8d30e8)

## Logger::Warning
```c++
Logger::Warning(...);
Logger::WarningTab(...) -> Logger::ScopedTab;
```
Output:

![image](https://github.com/Langulus/Logger/assets/1529601/9f0a139c-3be1-444b-b288-37294b9a451f)

## Logger::Verbose
```c++
Logger::Verbose(...);
Logger::VerboseTab(...) -> Logger::ScopedTab;
```
Output:

![image](https://github.com/Langulus/Logger/assets/1529601/13a4be14-b34e-43fd-934e-1df4f3b1fb5b)

## Logger::Info
```c++
Logger::Info(...);
Logger::InfoTab(...) -> Logger::ScopedTab;
```
Output:

![image](https://github.com/Langulus/Logger/assets/1529601/0ecf132c-f3a9-4a55-aa0b-0cd8142c628f)

## Logger::Message
```c++
Logger::Message(...);
Logger::MessageTab(...) -> Logger::ScopedTab;
```
Output:

![image](https://github.com/Langulus/Logger/assets/1529601/1d616d49-4057-4bf5-b211-8025ee4251ef)

## Logger::Special
```c++
Logger::Special(...);
Logger::SpecialTab(...) -> Logger::ScopedTab;
```
Output:

![image](https://github.com/Langulus/Logger/assets/1529601/2cce007c-4011-47a6-bcbc-1888bb543b05)

## Logger::Flow
```c++
Logger::Flow(...);
Logger::FlowTab(...) -> Logger::ScopedTab;
```
Output:

![image](https://github.com/Langulus/Logger/assets/1529601/11f325d9-3476-466d-8b09-ec50faa774a9)

## Logger::Input
```c++
Logger::Input(...);
Logger::InputTab(...) -> Logger::ScopedTab;
```
Output:

![image](https://github.com/Langulus/Logger/assets/1529601/ace7854b-0fb9-4090-9358-2fc6c4558357)

## Logger::Network
```c++
Logger::Network(...);
Logger::NetworkTab(...) -> Logger::ScopedTab;
```
Output:

![image](https://github.com/Langulus/Logger/assets/1529601/862e9c09-0735-4e6b-ab2a-81faf71822cd)

## Logger::OS
```c++
Logger::OS(...);
Logger::OSTab(...) -> Logger::ScopedTab;
```
Output:

![image](https://github.com/Langulus/Logger/assets/1529601/0a17dd4f-ccf2-4424-a33d-3ffb5cd947fe)

## Logger::Prompt
```c++
Logger::Prompt(...);
Logger::PromptTab(...) -> Logger::ScopedTab;
```
Output:

![image](https://github.com/Langulus/Logger/assets/1529601/96c90bd9-d169-4212-bf4b-5d78fcdfd44b)


# Secondary Functions
Additionally, there are a couple of context-dependent calls, that don't modify styling:

## Logger::Line
```c++
Logger::Line(...)
```

## Logger::Append
```c++
Logger::Append(...)
```

# Text arguments
All of the mentioned functions accept all string/character types, as well as types that are convertible to strings (either provided by you, or by {fmt} library). You can provide any number of arguments in two possible ways:
```c++
// Provided as variadic function arguments (recommended)
Logger::Special("The answer is ", 42, '!', " It's ", true, ", I tell ya!");
// Provided using std::cout style operator <<
Logger::Special() << "The answer is " << 42 << '!' << " It's " << true << ", I tell ya!";
```
Output:

![image](https://github.com/Langulus/Logger/assets/1529601/fe31afe5-a026-4a90-aaa2-ee24b9d0dc85)


# Command arguments
Logger accepts some special arguments, that change the logging state, such as tabulation, color and style.

## Colors
Here's a list of the available colors. These colors are encoded using ANSI/VT100 escape sequences when written in terminals, or HTML tags when logged in html files:
```c++
Logger::NoForeground // Sets foreground color to the default
Logger::NoBackground // Sets background color to the default

// Foreground colors:
Logger::Black
Logger::DarkRed
Logger::DarkGreen
Logger::DarkYellow
Logger::DarkBlue
Logger::DarkPurple
Logger::DarkCyan
Logger::Gray
Logger::DarkGray
Logger::Red
Logger::Green
Logger::Yellow
Logger::Blue
Logger::Purple
Logger::Cyan
Logger::White

// Background colors
Logger::BlackBgr
Logger::DarkRedBgr
Logger::DarkGreenBgr
Logger::DarkYellowBgr
Logger::DarkBlueBgr
Logger::DarkPurpleBgr
Logger::DarkCyanBgr
Logger::GrayBgr
Logger::DarkGrayBgr
Logger::RedBgr
Logger::GreenBgr
Logger::YellowBgr
Logger::BlueBgr
Logger::PurpleBgr
Logger::CyanBgr
Logger::WhiteBgr
```
You can set colors, by providing the appropriate value as an argument:
```c++
{
   auto scope = Logger::Section("Now testing foreground colors: ");
   Logger::Line(Logger::Black, "Black, ", Logger::Blue, "Blue, ", Logger::Cyan, "Cyan, ", Logger::DarkBlue, "Dark blue, ");
   Logger::Line(Logger::DarkCyan, "Dark cyan, ", Logger::DarkGray, "Dark gray, ", Logger::DarkGreen, "Dark green, ", Logger::DarkPurple, "Dark purple, ");
   Logger::Line(Logger::DarkRed, "Dark red, ", Logger::DarkYellow, "Dark yellow, ", Logger::Gray, "Gray, ", Logger::Green, "Green, ");
   Logger::Line(Logger::Purple, "Purple, ", Logger::Red, "Red, ", Logger::White, "White, ", Logger::Yellow, "Yellow, ");
}
{
   auto scope = Logger::Section("Now testing background colors: ");
   Logger::Line(Logger::BlackBgr, "Black, ", Logger::BlueBgr, "Blue, ", Logger::CyanBgr, "Cyan, ", Logger::DarkBlueBgr, "Dark blue, ");
   Logger::Line(Logger::DarkCyanBgr, "Dark cyan, ", Logger::DarkGrayBgr, "Dark gray, ", Logger::DarkGreenBgr, "Dark green, ", Logger::DarkPurpleBgr, "Dark purple, ");
   Logger::Line(Logger::DarkRedBgr, "Dark red, ", Logger::DarkYellowBgr, "Dark yellow, ", Logger::GrayBgr, "Gray, ", Logger::GreenBgr, "Green, ");
   Logger::Line(Logger::PurpleBgr, "Purple, ", Logger::RedBgr, "Red, ", Logger::WhiteBgr, "White, ", Logger::YellowBgr, "Yellow, ");
}
```
Output:

![image](https://github.com/Langulus/Logger/assets/1529601/441a04c0-734a-4944-8dad-7e43068c80f7)

## Emphasis
Much like colors, you can apply some emphasis styles. Unfortunately, most of these aren't available on Windows terminals.
```c++		
Logger::Bold       // Not working on windows                 
Logger::Faint      // Not working on windows                 
Logger::Italic     // Not working on windows                 
Logger::Underline  // Used in Logger::Section, for example
Logger::Blink      // Not working on windows                 
Logger::Reverse
Logger::Conceal    // Not working on windows                 
Logger::Strike     // Not working on windows                 
```

## Commands
Much like colors and emphasis, you can also provide some commands to change the logger state:
```c++
Logger::Clear      // Clear the console/log file                                  
Logger::NewLine    // Write a new line, with a timestamp and tabulation - style will be continued from the last pushed one
Logger::Pop        // Pop the style                                      
Logger::Push       // Push the style                                     
Logger::Invert     // Inverts background and foreground colors           
Logger::Reset      // Reset the style, popping all pushed styles                                   
Logger::Stylize    // Apply the last style                               
Logger::Tab        // Tab once on a new line after this command          
Logger::Untab      // Untab once, again on a new line after this command 
Logger::Time       // Write a short timestamp                            
Logger::ExactTime  // Write an exhaustive timestamp                      
```

## Tabulation
You can also use `Logger::Tabs{N}` as an argument to specify how many tabulations will be applied on next logged message.
⚠️ `Logger::Tabs{N}` should be used as the last argument, and will make the logging function return a `ScopedTab` that you should keep in a variable, that will automatically untab when out of scope. If you forget to keep that return value, you'll likely see no tabulation at all.
```c++
auto scopedTabs = Logger::Network("This is a network message", Logger::Tabs{3});
Logger::Line("This should be a continued network on a new line, without any prefix");
Logger::Append(", and this should be appended");
// Will automatically untab, when scopedTabs goes out of scope
```
Output:

![image](https://github.com/Langulus/Logger/assets/1529601/b821dfde-615c-4815-a49e-ea9a19aef316)

# Attachments
The logger interface allows for attachments via the following functions:
```c++
// Duplicator attachments repeat any logged message through each attachment
Logger::AttachDuplicator(Logger::A::Interface*);
Logger::DettachDuplicator(Logger::A::Interface*);

// Redirector attachments relay any logged messages through all redirectors and then consumes the message, so that it never reaches the terminal or any duplicators. This is especially useful when you use terminals for interfaces, and logging shouldn't interfere.
Logger::AttachRedirector(Logger::A::Interface*);
Logger::DettachRedirector(Logger::A::Interface*);
```

HTML logging works through an attachment:
```c++
#include <Logger/Logger.hpp>

int main(int argc, char* argv[]) {
   // Duplicate any logging messages to an external HTML file           
   Logger::ToHTML logFile {"logfile.htm"};
   Logger::AttachDuplicator(&logFile);

   // The message will appear both in the console, and in logfile.htm
   Logger::Message("Howdy!");
   return 0;
}
```
⚠️ Attachment objects aren't managed by the logger - you are responsible for creating and destroying them. Make sure you don't destroy an attachment before detaching it.

The logger library comes with two stock attachments:
 - `Logger::MessageSink` - with a global instance `Logger::MessageSinkInstance`. It consumes any message it receives. Useful if you want to disable logging, when attached via `Logger::AttachRedirector`.
 - `Logger::ToHTML` - you'll have to instantiate it yourself as shown in the example above - useful to redirect/duplicate any logging in an HTML file.

You can create your own attachments, by inheriting the `Logger::A::Interface`.

# Main Functions
Logging happens mainly through the following variadic functions, each with its distinct style:

## :white_circle: Logger::Section
```c++
Logger::Section(...);
```
Output:

![image](https://github.com/Langulus/Logger/assets/1529601/3582eb6b-57ad-45c4-b74e-14ee4854b369)

## :red_circle: Logger::Fatal
```c++
Logger::Fatal(...);
Logger::FatalTab(...);
```
Output:

![image](https://github.com/Langulus/Logger/assets/1529601/913ff215-bf21-4a34-996b-7426c81b7ac8)

## :o: Logger::Error
```c++
Logger::Error(...);
Logger::ErrorTab(...);
```
Output:

![image](https://github.com/Langulus/Logger/assets/1529601/98e42b92-8366-4e63-ac29-00421c8d30e8)

## :warning: Logger::Warning
```c++
Logger::Warning(...);
Logger::WarningTab(...);
```
Output:

![image](https://github.com/Langulus/Logger/assets/1529601/9f0a139c-3be1-444b-b288-37294b9a451f)

## :black_circle: Logger::Verbose
```c++
Logger::Verbose(...);
Logger::VerboseTab(...);
```
Output:

![image](https://github.com/Langulus/Logger/assets/1529601/13a4be14-b34e-43fd-934e-1df4f3b1fb5b)

## :information_source: Logger::Info
```c++
Logger::Info(...);
Logger::InfoTab(...);
```
Output:

![image](https://github.com/Langulus/Logger/assets/1529601/0ecf132c-f3a9-4a55-aa0b-0cd8142c628f)

## :white_square_button: Logger::Message
```c++
Logger::Message(...);
Logger::MessageTab(...);
```
Output:

![image](https://github.com/Langulus/Logger/assets/1529601/1d616d49-4057-4bf5-b211-8025ee4251ef)

## :ribbon: Logger::Special
```c++
Logger::Special(...);
Logger::SpecialTab(...);
```
Output:

![image](https://github.com/Langulus/Logger/assets/1529601/2cce007c-4011-47a6-bcbc-1888bb543b05)

## :arrow_forward: Logger::Flow
```c++
Logger::Flow(...);
Logger::FlowTab(...);
```
Output:

![image](https://github.com/Langulus/Logger/assets/1529601/11f325d9-3476-466d-8b09-ec50faa774a9)

## :video_game: Logger::Input
```c++
Logger::Input(...);
Logger::InputTab(...);
```
Output:

![image](https://github.com/Langulus/Logger/assets/1529601/ace7854b-0fb9-4090-9358-2fc6c4558357)

## :signal_strength: Logger::Network
```c++
Logger::Network(...);
Logger::NetworkTab(...);
```
Output:

![image](https://github.com/Langulus/Logger/assets/1529601/862e9c09-0735-4e6b-ab2a-81faf71822cd)

## :penguin: Logger::OS
```c++
Logger::OS(...);
Logger::OSTab(...);
```
Output:

![image](https://github.com/Langulus/Logger/assets/1529601/0a17dd4f-ccf2-4424-a33d-3ffb5cd947fe)

## :grey_question: Logger::Prompt
```c++
Logger::Prompt(...);
Logger::PromptTab(...);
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

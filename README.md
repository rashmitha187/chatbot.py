def chatbot_response(user_input):
    user_input = user_input.lower().strip()

    if user_input in ["hello", "hi", "hey"]:
        return "Hi!"
    elif user_input in ["how are you", "how r you"]:
        return "I'm fine, thanks!"
    elif user_input in ["bye", "goodbye"]:
        return "Goodbye!"
    else:
        return "I didn't understand that."

print("Chatbot: Hi! Type 'bye' to exit.")

while True:
    user = input("You: ")
    reply = chatbot_response(user)
    print("Chatbot:", reply)

    if user.lower().strip() == "bye":
        break
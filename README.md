app-container {
  width: 400px;
  margin: 50px auto;
  font-family: 'Segoe UI', sans-serif;
  display: flex;
  flex-direction: column;
  border: 1px solid #ddd;
  border-radius: 15px;
  overflow: hidden;
  box-shadow: 0 10px 25px rgba(0,0,0,0.1);
}

h1 {
  text-align: center;
  background-color: #3498db;
  color: white;
  margin: 0;
  padding: 15px;
  font-size: 1.2rem;
}

.chat-box {
  flex: 1;
  padding: 10px;
  background: #f9f9f9;
  overflow-y: auto;
  display: flex;
  flex-direction: column;
  gap: 10px;
}

.message {
  max-width: 70%;
  padding: 10px 15px;
  border-radius: 20px;
  font-size: 0.95rem;
  line-height: 1.2;
}

.message.bot {
  background-color: #ecf0f1;
  align-self: flex-start;
}

.message.user {
  background-color: #3498db;
  color: white;
  align-self: flex-end;
}

.input-field {
  display: flex;
  border-top: 1px solid #ddd;
}

.input-field input {
  flex: 1;
  padding: 10px 15px;
  border: none;
  outline: none;
  font-size: 1rem;
}

.input-field button {
  padding: 10px 15px;
  background-color: #3498db;
  color: white;
  border: none;
  cursor: pointer;
  font-weight: bold;
}

.input-field button:hover {
  background-color: #2980b9;
}


import React, { useState, useRef, useEffect } from "react";
import ChatBox from "./Components/ChatBox";
import InputField from "./Components/InputField";
import "./App.css";

function App() {
  const [messages, setMessages] = useState([
    { id: 1, text: "Hi there!", sender: "bot" },
    { id: 2, text: "Hello! How can I help you?", sender: "bot" },
  ]);

  const messagesEndRef = useRef(null);

  const sendMessage = (text) => {
    if (!text.trim()) return;
    const newMessage = { id: messages.length + 1, text, sender: "user" };
    setMessages((prev) => [...prev, newMessage]);
  };

  // Auto-scroll to bottom when messages update
  useEffect(() => {
    messagesEndRef.current?.scrollIntoView({ behavior: "smooth" });
  }, [messages]);

  return (
    <div className="app-container">
      <h1>Chat Application</h1>
      <ChatBox messages={messages} messagesEndRef={messagesEndRef} />
      <InputField sendMessage={sendMessage} />
    </div>
  );
}

import React from "react";
import Message from "./Message";

const ChatBox = ({ messages, messagesEndRef }) => {
  return (
    <div className="chat-box">
      {messages.map((msg) => (
        <Message key={msg.id} text={msg.text} sender={msg.sender} />
      ))}
      <div ref={messagesEndRef} />
    </div>
  );
};

export default ChatBox;




import React, { useState } from "react";

const InputField = ({ sendMessage }) => {
  const [input, setInput] = useState("");

  const handleSend = () => {
    sendMessage(input);
    setInput("");
  };

  const handleKeyPress = (e) => {
    if (e.key === "Enter") handleSend();
  };

  return (
    <div className="input-field">
      <input
        type="text"
        placeholder="Type a message..."
        value={input}
        onChange={(e) => setInput(e.target.value)}
        onKeyPress={handleKeyPress}
      />
      <button onClick={handleSend}>Send</button>
    </div>
  );
};

export default InputField;

import React from "react";

const Message = ({ text, sender }) => {
  return (
    <div className={`message ${sender}`}>
      <p>{text}</p>
    </div>
  );
};

export default Message;

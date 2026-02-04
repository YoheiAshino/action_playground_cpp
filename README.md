# action_playground_cpp

## 概要 / Overview

### 日本語
- ROS2 の **Action 通信（goal / feedback / result / cancel）** の基本挙動を、
  最小構成の C++ 実装で確認するサンプルです。
- Service や Topic では表現しづらい 
  **「時間のかかる処理＋途中経過＋キャンセル」** を扱うことを目的としています。

### English
- A minimal C++ example to understand **ROS2 Action communication**
  (goal / feedback / result / cancel).
- This repository focuses on use cases that are difficult to handle
  with Topics or Services, such as **long-running tasks with progress and cancellation**.

---

## 目的 / Why

### 日本語
- Action を「API」としてではなく、 
  **設計上どういう責務を持つ通信手段か**として理解するため。
- Service / Topic との使い分けを説明できるようになることを目的としています。

### English
- To understand Actions as a **design choice**, not just an API.
- To clarify when Actions should be used instead of Services or Topics.

---

## 環境 / Environment
- ROS 2: Humble
- OS: Ubuntu
- Language: C++

---

## Run

### Action Server
```bash
ros2 run action_playground_cpp fibonacci_server
```

## インタフェース / Interfaces
### Action
- Action name: /fibonacci
- Type: example_interfaces/action/Fibonacci
Goal
```
int32 order
```
Feedback
```
int32[] sequence
```
Result
```
int32[] sequence
```
## 動作確認 / How to send a goal
別ターミナルで以下を実行：
```bash
ros2 action list
ros2 action info /fibonacci
```
ゴール送信：
```bash
ros2 action send_goal /fibonacci example_interfaces/action/Fibonacci "{order: 8}"
```
キャンセル：
```bash
ros2 action cancel /fibonacci
```
## 挙動の説明 / Behavior
### 日本語
- ゴールを送信すると、Action Server は処理を開始する
- 処理中、一定周期で feedback が返される
- クライアントは処理途中で cancel を送信できる
- 処理完了時、最終的な result が返される
### English
- When a goal is sent, the Action Server starts processing
- During execution, feedback is periodically published
- The client can cancel the goal while it is running
- A final result is returned when processing finishes

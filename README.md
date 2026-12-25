Подключение

dotnet nuget add source "https://nuget.pkg.github.com/Lunto-Erfil/index.json" --name github --username ТВОЙ_ЛОГИН --password ТВОЙ_ТОКЕН --store-password-in-clear-text
dotnet add package Todo.Core --version 0.1.0

Пример

using Todo.Core;

var list = new TodoList();
var task = list.Add("Купить кисель");
list.MarkDone(task.Id);
list.Save("tasks.json");
list.Load("tasks.json");
list.Remove(task.Id);

Тест

dotnet test

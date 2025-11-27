{
  "nodes": [
    {
      "id": "StartEvent_1",
      "type": "startEvent",
      "name": "Начало процесса",
      "actor": "",
      "lane": "",
      "incoming": [],
      "outgoing": ["Flow_1"]
    },
    {
      "id": "Task_1",
      "type": "userTask",
      "name": "Подписаться на определенные данные (топики) для сохранения в DWH",
      "actor": "actor1",
      "lane": "Lane_1",
      "incoming": ["Flow_1"],
      "outgoing": ["Flow_2"]
    },
    {
      "id": "Task_2",
      "type": "userTask",
      "name": "Централизованное хранение данных из Kafka (DWH)",
      "actor": "actor3",
      "lane": "Lane_3",
      "incoming": ["Flow_2"],
      "outgoing": ["Flow_3"]
    },
    {
      "id": "Task_3",
      "type": "userTask",
      "name": "Отслеживание историчности данных",
      "actor": "actor3",
      "lane": "Lane_3",
      "incoming": ["Flow_3"],
      "outgoing": ["Flow_4"]
    },
    {
      "id": "Task_4",
      "type": "userTask",
      "name": "Визуализация данных для построения дашбордов",
      "actor": "actor1",
      "lane": "Lane_1",
      "incoming": ["Flow_4"],
      "outgoing": ["Flow_5"]
    },
    {
      "id": "Task_5",
      "type": "userTask",
      "name": "Отображение количества объектов городского хозяйства по округам/районам",
      "actor": "actor1",
      "lane": "Lane_1",
      "incoming": ["Flow_5"],
      "outgoing": ["Flow_6"]
    },
    {
      "id": "Task_6",
      "type": "userTask",
      "name": "Управление подписками на топики",
      "actor": "actor3",
      "lane": "Lane_3",
      "incoming": ["Flow_6"],
      "outgoing": ["Flow_7"]
    },
    {
      "id": "Task_7",
      "type": "userTask",
      "name": "Обработка данных из Kafka в реальном времени",
      "actor": "actor3",
      "lane": "Lane_3",
      "incoming": ["Flow_7"],
      "outgoing": ["EndEvent_1"]
    },
    {
      "id": "EndEvent_1",
      "type": "endEvent",
      "name": "Конец процесса",
      "actor": "",
      "lane": "",
      "incoming": ["Flow_7"],
      "outgoing": []
    }
  ],
  "validation": {
    "encoding_check": "UTF-8 preserved",
    "lane_conflicts": [],
    "flow_mismatches": []
  }
}
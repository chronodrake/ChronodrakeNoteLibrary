---
topic: "计时器功能实现"
source: "[[迁移/原始笔记/计算机/计算机组成原理与计算机系统学习/C# For Unity碎片式学习]]"
source_path: "计算机/计算机组成原理与计算机系统学习/C# For Unity碎片式学习.md"
atomic: true
date: 2026-08-08
up:
  - "[[迁移/原始笔记/计算机/计算机组成原理与计算机系统学习/C# For Unity碎片式学习]]"
---
# 计时器功能实现

> [!source] 原始来源：[[迁移/原始笔记/计算机/计算机组成原理与计算机系统学习/C# For Unity碎片式学习]]

```cs
public class Timer : MonoBehaviour
{
    // Start is called before the first frame update
    private bool isRunning;
    private float currentTime;
    public string FormattedTime => FormatTime(currentTime);
    void Start()
    {
        StartTimer();
    }

    // Update is called once per frame
    void Update()
    {
        currentTime += isRunning ? Time.deltaTime : 0f;
    }

    public void StartTimer()
    {
        isRunning = true;
        currentTime = 0f;
    }

    public void StopTimer()
    {
        isRunning = false;
    }
    private string FormatTime(float time)
    {
        int minutes = Mathf.FloorToInt(time / 60);
        int seconds = Mathf.FloorToInt(time % 60);
        int milliseconds = Mathf.FloorToInt((time * 1000) % 1000);
        return $"{minutes:00}:{seconds:00}:{milliseconds:000}";
    }

}
```

- 可以使用Time.deltaTime属性递增秒数
- 可以使用取整取余的方法计算分钟和秒

- CS语法糖：
  - `public string FormattedTime => FormatTime(currentTime);`直接用lambda构建读取`get`框架

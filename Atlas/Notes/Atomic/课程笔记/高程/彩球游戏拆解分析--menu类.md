---
topic: "menu类"
source: "[[迁移/原始笔记/课程笔记/高程/彩球游戏拆解分析]]"
source_path: "课程笔记/高程/彩球游戏拆解分析.md"
atomic: true
date: 2026-08-08
up:
  - "[[迁移/原始笔记/课程笔记/高程/彩球游戏拆解分析]]"
---
# menu类

> [!source] 原始来源：[[迁移/原始笔记/课程笔记/高程/彩球游戏拆解分析]]

- 目的性：统一管理菜单初始化不同的用户交互类



```cpp
// 游戏逻辑层
class Game {
  public:
    Game(int width, int height, int generateBallsCount, int mode)
    {
        this->width = width;
        this->height = height;
        this->mode = mode;
        score = 0;

        // 初始化有没有球的布尔数组，地图的球填充白色
        for (int i = 0; i < MAP_ROW; i++) {
            for (int j = 0; j < MAP_COL; j++) {
                hasBall[i][j] = false;
                Ball ball;
                ball.mapCoordinate = {i, j};
                ball.color = COLOR_WHITE;
                ball.isSelect = false;
                map[i][j] = ball;
            }
        }

        for (int i = 0; i < ballsSpeices + 2; i++) {
            colorCount[i] = 0;
        }

        srand(time(0)); // 随机种子

        switch (mode) {
            case 2:
            case 6:
                generateBalls(width * height showGenerateBalls);
                break;
            default:
                generateBalls(defalutGenerateBalls);
                break;
        }
    }

    // 公有方法
    // 监听UI事件总线上的事件
    void listener(Message message)
    {
        switch (message.messageType) {
            case BALLSMOVE:
                moveBall(message.Src, message.Dst);
                break;
            case SELECTBALL:
                selectBall(message.selectPoint, message.isSelected);
                break;
            default:
                break;
        }
    }
    // 面相对象的封装
    int getScore()
    {
        return score;
    }
    int getHeight()
    {
        return height;
    }
    int getWidth()
    {
        return width;
    }
    int getColor(int row, int col)
    {
        if (row <= width && col <= height) {
            return map[row][col].color;
        }
        else {
            std::cout << "debug：访问越界了你个傻逼" << std::endl;
            return -1;
        }
    }

    bool isHasBall(int row, int col)
    {
        if (row <= width && col <= height) {
            return hasBall[row][col];
        }
        else {
            std::cout << "debug：访问越界了你个傻逼" << std::endl;
            return false;
        }
    }
    Ball nextBalls[NEXT_BALLS_NUM];

  private:
    Ball map[MAP_ROW][MAP_COL];
    bool hasBall[MAP_ROW][MAP_COL];
    int colorCount[ballsSpeices + 1 + ballsColorStart];

    int score;
    int width;
    int height;
    int mode;

    UI *curUI;

    void selectBall(Point selected, bool isSelected)
    {
        map[selected.x][selected.y].isSelect = isSelected;
        Message updateMessage;
        updateMessage.messageType = NEEDUPDATE;
        curUI->broadcastEvent(updateMessage);
    }

    int moveBall(Point start, Point end)
    {
        // 处理移动失败，广播消息
        if (start.x == end.x && start.y == end.y) {
            Message messageForFail;
            messageForFail.messageType = MOVEFAIL1;
            curUI->broadcastEvent(messageForFail);
            return -1;
        }
        if (!hasBall[start.x][start.y]) {
            Message messageForFail;
            messageForFail.messageType = MOVEFAIL2;
            curUI->broadcastEvent(messageForFail);
            return -2;
        }
        if (hasBall[end.x][end.y]) {
            Message messageForFail;
            messageForFail.messageType = MOVEFAIL3;
            curUI->broadcastEvent(messageForFail);
            return -3;
        }

        // 定义寻路的路径
        Point path[MAP_ROW * MAP_ROW];

        for (int i = 0; i < MAP_ROW * MAP_COL; i++) {
            path[i].x = -1;
            path[i].y = -1;
        }

        // bfs实现最短路
        bool hasPath = bfsFindPath(start, end, hasBall, path, width, height);
        if (!hasPath) {
            Message messageForFail;
            messageForFail.messageType = MOVEFAIL4;
            curUI->broadcastEvent(messageForFail);
            return -4; // bfs找不到路！
        }

        // 寻路成功，广播路径消息过去供渲染
        Message pathMessage;
        pathMessage.messageType = MOVEPATH;
        pathMessage.path = path;
        curUI->broadcastEvent(pathMessage);

        hasBall[start.x][start.y] = false;
        Ball moveBall = map[start.x][start.y];
        map[end.x][end.y] = moveBall;
        Ball oriBall;
        oriBall.mapCoordinate = {start.x, start.y};
        oriBall.color = COLOR_WHITE;
        map[start.x][start.y] = oriBall;

        // 移动成功，广播移动成功的消息供渲染
        Message moveMessage;
        moveMessage.messageType = MOVEFORRENDER;
        moveMessage.Src = start;
        moveMessage.Dst = end;
        curUI->broadcastEvent(moveMessage);

        isEndding();
        // 判断游戏是否结束

        return 0;
    }

    // 处理小球消除
    void handleElimination()
    {
        bool hasElimination = false;
        // 记录哪些小球需要被消除
        bool eliminate[MAP_ROW][MAP_COL] = {false};
        int dirs[4][2] = {{0, 1}, {1, 0}, {1, 1}, {1, -1}};
        int count = 0;

        for (int i = 0; i < MAP_ROW; i++) {
            for (int j = 0; j < MAP_COL; j++) {
                if (!hasBall[i][j] || eliminate[i][j]) {
                    continue;
                }

                int nowColor = map[i][j].color;

                // 向上下左右方向扩散
                for (int d = 0; d < 4; d++) {
                    int dx = dirs[d][0]; // 行偏移
                    int dy = dirs[d][1]; // 列偏移
                    count = 1;
                    while (true) {
                        int nx = i + dx * count;
                        int ny = j + dy * count;
                        // 越界则停止
                        if (nx >= MAP_ROW || ny < 0 || ny >= MAP_COL ||
                            !hasBall[nx][ny] || map[nx][ny].color != nowColor) {
                            break;
                        }
                        count++;
                    }
                    // 标记可消除
                    if (count >= 5) {
                        hasElimination = true;
                        for (int k = 0; k < count; k++) {
                            int nx = i + dx * k;
                            int ny = j + dy * k;
                            eliminate[nx][ny] = true;
                        }
                    }
                }
            }
        }
        // 消除所有可消除的球
        if (hasElimination) {
            for (int i = 0; i < MAP_ROW; i++) {
                for (int j = 0; j < MAP_COL; j++) {
                    if (eliminate[i][j]) {
                        hasBall[i][j] = false;
                        Ball ball;
                        ball.mapCoordinate = {i, j};
                        ball.color = COLOR_WHITE;
                        ball.isSelect = false;
                        map[i][j] = ball;
                        // 依旧白色球填充

                        Message eliminationMessage;
                        eliminationMessage.messageType = ELIMINATION;
                        Point curPoint = {i, j};
                        eliminationMessage.eliminatedPoint = curPoint;
                        curUI->broadcastEvent(eliminationMessage);
                    }
                }
            }
            score += (count - 1) * (count - 2); // 更新分数
        }
        else {
            updateNextBalls();
            generateNextBalls();
        }
        // 广播需要更新渲染的消息，供渲染和后续处理
        countBalls(); // 更新小球数量
        Message eliminationMessage;
        eliminationMessage.messageType = NEEDUPDATE;
        curUI->broadcastEvent(eliminationMessage);
    }

    // 更新下一组球
    void updateNextBalls()
    {
        for (int i = 0; i < NEXT_BALLS_NUM; i++) {
            Ball curBall = generateOneBalls();
            if (hasBall[curBall.mapCoordinate.x][curBall.mapCoordinate.y]) {
                i--;
                break;
            }
            else {
                curBall.color = nextBalls[i].color;
                map[curBall.mapCoordinate.x][curBall.mapCoordinate.y] = curBall;
                hasBall[curBall.mapCoordinate.x][curBall.mapCoordinate.y] =
                    true;
            }
        }
    }

    // 更新完后提供下一组球的渲染
    void generateNextBalls()
    {
        for (int i = 0; i < NEXT_BALLS_NUM; i++) {
            Ball curBall = nextBalls[i];
        }
    }

    // 在地图上生成指定数量的小球
    void generateBalls(int nums)
    {
        for (int i = 0; i < nums; i++) {
            Ball curBall = generateOneBalls();
            // 小球的生成逻辑
            if (hasBall[curBall.mapCoordinate.x][curBall.mapCoordinate.y]) {
                i--;
                break;
            }
            else {
                map[curBall.mapCoordinate.x][curBall.mapCoordinate.y] = curBall;
                hasBall[curBall.mapCoordinate.x][curBall.mapCoordinate.y] =
                    true;
            }
        }
    }

    // 统计各种小球的数量
    void countBalls()
    {
        for (int i = ballsColorStart; i < ballsSpeices + 1 + ballsColorStart;
             i++) {
            colorCount[i] = 0;
        }
        for (int i = 0; i < width; i++) {
            for (int j = 0; j < height; j++) {
                colorCount[map[i][j].color]++;
            }
        }
    }
    // 判断游戏是否结束
    void isEndding()
    {
        if (colorCount[COLOR_WHITE] == 0) {
            gameOver(false);
        }
        else if (colorCount[COLOR_WHITE] == height * width) {
            gameOver(true);
        }
    }

    // 处理游戏结束，广播信息
    void gameOver(bool isWinning)
    {
        Message endMessage;
        endMessage.messageType = NEEDUPDATE;
        endMessage.isWining = isWinning;
        curUI->broadcastEvent(endMessage);
    }

    // 随机生成一个小球，不考虑位置重合
    Ball generateOneBalls()
    {
        Point curPoint;
        Ball curBall;
        curPoint.y = rand() % height + 1;
        // 为了方便我们实现后期的算法，我们规约小球从1开始计算下标
        curPoint.x = rand() % width + 1;
        curBall.color = rand() % ballsSpeices + ballsColorStart;
        curBall.isSelect = false;
        curBall.mapCoordinate = curPoint;

        return curBall;
    }
};
```



消息类型	广播触发时机	携带核心参数
NEEDUPDATE	1. 源球选中 / 取消选中状态改变2. 彩球消除完成3. 新球生成后4. 游戏结束时	可选：isWining（游戏胜负）
MOVEFAIL1	用户选择的目标位置与已选中的源位置完全相同	无
MOVEFAIL2	1. 用户选择的源点坐标越界2. 用户选择的源点位置没有彩球	无
MOVEFAIL3	1. 用户选择的目标点坐标越界2. 用户选择的目标点位置已有彩球	无
MOVEFAIL4	BFS 寻路算法未找到源点到目标点的可用通路	无
MOVEPATH	BFS 寻路成功，准备播放彩球移动动画	path：完整移动路径坐标数组
MOVEFORRENDER	彩球移动逻辑完成，地图数据已更新	Src：源坐标Dst：目标坐标
ELIMINATION	检测到可消除彩球，逐个执行消除操作时	eliminatedPoint：被消除坐标
GAMEOVER	游戏区域无空白格子（失败）或所有球被消除（胜利）	isWining：游戏胜负状态、





OOP是一种用程序语言（形式语言）来建模和表征世界的方式。

那么，我们的感官世界（现象界）的基本原子对象是什么呢？我们的观点是变化——系统的演化过程。

先抛弃我们形成的一切语义，我们所感知的世界就是混沌的信号，这些信号的本质对我们来说只有一种 —》变化，不同是变化的一种（函数式编程里面认为值是函数），变化由矛盾（巴门尼德与芝诺的观点）产生，变化本身作为违背不矛盾律的存在，表征了一个不同到另一个不同的“矛盾”。

lambda演算告诉我们变化可以表征各种复杂的系统

接下来是类型，类型是对变化的“切割”，我们认识世界实际上是通过切割的方式，将不同变化区分为不同的“对象”，这些变化经过结构化涌现出系统（结构），这些系统（结构）可以被类型切割，类型是切割的形式，变化是被切割的质料

对某个对象下类型断言的形式就是切割的过程

我们的语言是一个一阶符号动力系统，语言本身表征了我们对世界的认识过程，是我们建模的过程

形式语言也是语言，所以编程语言也通过同样具有动力学性质的lambda演算来建模变化，通过类型系统来切分变化（态射、变化、演化、函数、算子等等等等本质都是变化）

本体论认为S 是 P（S是P类型的一个实例）的S即为本体，是被切割的对象（那一坨变化）

程序语言的所谓本体是图灵机的状态空间（状态空间、解空间、相空间是建模变化的一种方式，也是一种切分的方式，把系统的状态切分到）

类型本身在干的第一个事情就是切分，切分我们的状态空间

OOP的第一个作用就是切分上下文，把复杂系统解耦合

第二个作用是表征更复杂的层级关系，进行封装（封装的本质是现象界和本体界的分野）

面相抽象，而非具体，我们只用关注规约，不用关注实现



本次作业就是一个系统
激励：用户输入

反馈：屏幕绘制

中间环节为游戏逻辑层

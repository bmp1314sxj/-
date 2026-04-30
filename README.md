# -
开源代码
import json
import random
from datetime import datetime

# ====================== 1. 模拟电商系统数据（订单/物流/知识库）======================
# 模拟订单数据库
ORDER_DB = {
    "DD2025001": {"status": "待发货", "product": "无线蓝牙耳机", "user": "小明"},
    "DD2025002": {"status": "运输中", "product": "夏季纯棉T恤", "user": "小红"},
    "DD2025003": {"status": "已签收", "product": "智能保温杯", "user": "小刚"},
    "DD2025004": {"status": "已退款", "product": "手机支架", "user": "小李"},
}

# 模拟物流信息
LOGISTICS_DB = {
    "DD2025002": {"company": "中通快递", "no": "731000223355", "detail": "【广州市】快件已发出，正在发往北京"},
    "DD2025003": {"company": "顺丰速运", "no": "SF123456789", "detail": "【北京市】快件已签收，签收人：本人"}
}

# 售后知识库
AFTER_SALE_KNOWLEDGE = {
    "退货": "7天无理由退货，商品不影响二次销售可申请，运费由商家承担",
    "退款": "未发货秒退，已发货需拒收/退货后退款",
    "发货": "16点前订单当天发货，16点后次日发货",
    "质量问题": "提供照片/视频可免费换货+报销运费",
}

# 售后日志（用于复盘）
AFTER_SALE_LOG = []

# ====================== 2. 核心Agent1：接待Agent（意图识别）======================
def reception_agent(user_input):
    """
    接待Agent：识别用户意图（退货/退款/物流/发货/质量问题/投诉）
    """
    user_input = user_input.strip()
    intent = "未知问题"

    if "退款" in user_input: intent = "退款"
    elif "退货" in user_input: intent = "退货"
    elif "物流" in user_input or "到哪" in user_input or "快递" in user_input: intent = "物流查询"
    elif "发货" in user_input: intent = "发货时间"
    elif "坏了" in user_input or "质量" in user_input or "不能用" in user_input: intent = "质量问题"
    elif "投诉" in user_input or "不满" in user_input: intent = "投诉"

    print(f"【接待Agent】已识别意图：{intent}")
    return intent

# ====================== 3. 核心Agent2：信息Agent（自动拉取订单/物流/政策）======================
def info_agent(order_id, intent):
    """
    信息Agent：自动查询订单、物流、售后政策
    """
    result = {}

    # 1. 查询订单
    if order_id in ORDER_DB:
        result["order"] = ORDER_DB[order_id]
    else:
        result["order"] = "订单不存在"

    # 2. 查询物流
    if intent == "物流查询" and order_id in LOGISTICS_DB:
        result["logistics"] = LOGISTICS_DB[order_id]
    else:
        result["logistics"] = "无物流信息"

    # 3. 查询售后政策
    if intent in AFTER_SALE_KNOWLEDGE:
        result["policy"] = AFTER_SALE_KNOWLEDGE[intent]
    else:
        result["policy"] = "请联系人工客服"

    return result

# ====================== 4. 核心Agent3：处理Agent（自动生成解决方案）======================
def handle_agent(order_id, intent, info):
    """
    处理Agent：自动执行售后操作（退款、退货、查物流、回复话术）
    """
    reply = ""
    order = info["order"]
    logistics = info["logistics"]
    policy = info["policy"]

    if intent == "退款":
        if order["status"] == "待发货":
            ORDER_DB[order_id]["status"] = "已退款"
            reply = f"✅ 自动退款成功！订单【{order_id}】未发货，已全额退款，预计1-3分钟到账"
        else:
            reply = f"ℹ️ 订单【{order_id}】{order['status']}，需拒收/退货后才能退款\n政策：{policy}"

    elif intent == "退货":
        reply = f"📦 自动为您生成退货地址：\n地址：广东省广州市天河区XX大厦\n退货政策：{policy}"

    elif intent == "物流查询":
        if logistics != "无物流信息":
            reply = f"🚚 订单【{order_id}】物流信息：\n快递公司：{logistics['company']}\n运单号：{logistics['no']}\n最新：{logistics['detail']}"
        else:
            reply = f"ℹ️ 订单【{order_id}】暂无物流，仓库正在加急打包~"

    elif intent == "发货时间":
        reply = f"⏰ 发货说明：{policy}"

    elif intent == "质量问题":
        reply = f"🔧 质量问题处理：{policy}\n请您发送商品问题照片，我将为您优先处理！"

    elif intent == "投诉":
        reply = f"⚠️ 已自动转接人工专员处理您的投诉，将在1分钟内联系您~"

    else:
        reply = "🙏 抱歉，我没理解您的问题，已为您转接人工客服"

    # 记录日志（用于复盘）
    log = {
        "time": datetime.now().strftime("%Y-%m-%d %H:%M:%S"),
        "order_id": order_id,
        "intent": intent,
        "reply": reply
    }
    AFTER_SALE_LOG.append(log)

    return reply

# ====================== 5. 核心Agent4：复盘Agent（数据统计/报表）======================
def review_agent():
    """
    复盘Agent：自动生成售后数据报表
    """
    total = len(AFTER_SALE_LOG)
    if total == 0:
        return "📊 今日暂无售后记录"

    # 意图统计
    intent_count = {}
    for log in AFTER_SALE_LOG:
        intent = log["intent"]
        intent_count[intent] = intent_count.get(intent, 0) + 1

    # 自动处理率
    auto_rate = round((total - intent_count.get("投诉", 0) - intent_count.get("未知问题", 0)) / total * 100, 2)

    report = f"""
📊 电商售后智能Agent 今日复盘报表
--------------------------------
总处理量：{total} 单
自动处理率：{auto_rate}%
问题类型分布：
"""
    for k, v in intent_count.items():
        report += f"  • {k}：{v} 单\n"
    report += "--------------------------------"
    return report

# ====================== 6. 主流程：全链路智能售后入口 ======================
def after_sale_agent_main(order_id, user_input):
    """
    全链路智能售后Agent 主函数
    流程：接待 → 信息 → 处理 → 记录
    """
    print("=" * 50)
    print(f"用户咨询：{user_input}")
    print(f"订单编号：{order_id}")

    # 1. 接待Agent：意图识别
    intent = reception_agent(user_input)

    # 2. 信息Agent：查询数据
    info = info_agent(order_id, intent)

    # 3. 处理Agent：自动回复
    reply = handle_agent(order_id, intent, info)

    # 输出结果
    print("\n💬 智能客服回复：")
    print(reply)
    print("=" * 50 + "\n")
    return reply

# ====================== 测试运行 ======================
if __name__ == '__main__':
    print("🚀 电商售后全链路智能处理Agent 已启动")

    # 模拟用户咨询1：退款
    after_sale_agent_main("DD2025001", "我要退款")

    # 模拟用户咨询2：物流查询
    after_sale_agent_main("DD2025002", "我的快递到哪了")

    # 模拟用户咨询3：退货
    after_sale_agent_main("DD2025003", "我想退货")

    # 模拟用户咨询4：质量问题
    after_sale_agent_main("DD2025003", "杯子坏了，质量有问题")

    # 复盘Agent：生成日报表
    print(review_agent())

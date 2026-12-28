import streamlit as st

# ตั้งค่าหน้าเว็บ (ขนาดกระทัดรัดเหมือนหน้าจอแอปมือถือ/แท็บเล็ต)
st.set_page_config(
    page_title="สื่อการเรียนรู้: การแบ่งเซลล์ ม.4",
    page_icon="📖",
    layout="centered",
)

# --- Custom CSS ให้หน้าตาตรงกับดีไซน์ที่ออกแบบไว้ ---
st.markdown(
    """
<style>
    @import url('https://fonts.googleapis.com/css2?family=Prompt:wght@400;500;600;700&display=swap');

    html, body, [class*="css"] {
        font-family: 'Prompt', sans-serif !important;
        color: #1B365D;
    }

    /* พื้นหลังหลักและกรอบแอป */
    .stApp {
        background-color: #F4F8FD;
    }
    .block-container {
        max-width: 480px !important;
        padding-top: 1.5rem !important;
        padding-bottom: 2.5rem !important;
        background-color: #FFFFFF;
        border-radius: 20px;
        border: 2px solid #C6DDF2;
        box-shadow: 0 8px 24px rgba(37, 94, 148, 0.08);
        margin-top: 1rem;
        margin-bottom: 1.5rem;
    }

    /* ซ่อนเมนูและ Footer เดิมของ Streamlit */
    #MainMenu, footer, header {visibility: hidden;}

    /* แถบหัวข้อด้านบน */
    .top-banner {
        background: linear-gradient(180deg, #DCEBFB 0%, #EAF3FC 100%);
        border-bottom: 3px solid #A8CBEB;
        border-radius: 16px 16px 0 0;
        padding: 18px 16px;
        text-align: center;
        margin: -1.5rem -1rem 1.2rem -1rem;
        font-size: 1.35rem;
        font-weight: 700;
        color: #1B365D;
    }
    .top-banner-pass {
        background: linear-gradient(180deg, #CBE4FA 0%, #E7F2FC 100%);
        border-bottom: 3px solid #9EC5EA;
        border-radius: 16px 16px 0 0;
        padding: 20px 16px;
        text-align: center;
        margin: -1.5rem -1rem 1.2rem -1rem;
    }
    .top-banner-fail {
        background: linear-gradient(180deg, #DCE8F5 0%, #EDF3F9 100%);
        border-bottom: 3px solid #B5CAE0;
        border-radius: 16px 16px 0 0;
        padding: 20px 16px;
        text-align: center;
        margin: -1.5rem -1rem 1.2rem -1rem;
    }
    .banner-icon {
        font-size: 2.6rem;
        line-height: 1.2;
        margin-bottom: 6px;
    }
    .banner-title {
        font-size: 1.35rem;
        font-weight: 700;
        color: #1B365D;
    }

    /* ป้ายหัวข้อสีน้ำเงินเข้ม (Pill Badge) */
    .pill-center-wrap {
        text-align: center;
        margin-bottom: -14px;
        position: relative;
        z-index: 2;
    }
    .pill-left-wrap {
        text-align: left;
        margin-left: 12px;
        margin-bottom: -14px;
        position: relative;
        z-index: 2;
    }
    .pill-badge {
        display: inline-block;
        background-color: #255E94;
        color: #FFFFFF;
        font-weight: 600;
        font-size: 0.95rem;
        padding: 5px 20px;
        border-radius: 999px;
        box-shadow: 0 2px 6px rgba(37, 94, 148, 0.2);
    }

    /* กล่องการ์ดสีฟ้าอ่อน */
    .blue-box {
        background-color: #EEF5FC;
        border: 2px solid #A8CBEB;
        border-radius: 16px;
        padding: 22px 16px 16px 16px;
        margin-bottom: 16px;
    }

    /* การ์ดเนื้อหาย่อยด้านใน (มีข้อความซ้าย + ไอคอนและเลขหน้าขวา) */
    .lesson-flex {
        display: flex;
        justify-content: space-between;
        align-items: center;
        gap: 12px;
    }
    .lesson-text {
        flex: 1;
        font-size: 0.92rem;
        line-height: 1.55;
        color: #1B365D;
    }
    .lesson-side {
        text-align: center;
        min-width: 82px;
        background: #FFFFFF;
        border: 1.5px solid #B8D4EE;
        border-radius: 12px;
        padding: 8px 6px;
    }
    .lesson-side-icon {
        font-size: 2rem;
    }
    .lesson-page-num {
        font-size: 0.78rem;
        color: #4A6B8A;
        font-weight: 600;
        margin-top: 2px;
    }

    /* การ์ดแสดงผลคะแนน (หน้าผ่าน/ไม่ผ่าน) */
    .result-card {
        background-color: #EEF5FC;
        border: 2px solid #A8CBEB;
        border-radius: 16px;
        padding: 14px 16px;
        margin-bottom: 14px;
    }
    .result-row {
        display: flex;
        align-items: center;
        gap: 10px;
        font-size: 1.05rem;
        font-weight: 600;
        color: #1B365D;
        margin-bottom: 10px;
    }
    .score-pill {
        background-color: #FFFFFF;
        border: 2px solid #B8D4EE;
        border-radius: 999px;
        text-align: center;
        font-size: 1.35rem;
        font-weight: 700;
        color: #1B365D;
        padding: 6px 20px;
        margin: 0 18px;
    }
    .status-pill-pass {
        background-color: #B9DCFA;
        color: #154A80;
        border-radius: 999px;
        text-align: center;
        font-size: 1.05rem;
        font-weight: 700;
        padding: 6px 24px;
        width: fit-content;
        margin: 0 auto;
    }
    .status-pill-fail {
        background-color: #BBD4EA;
        color: #1B365D;
        border-radius: 999px;
        text-align: center;
        font-size: 1.05rem;
        font-weight: 700;
        padding: 6px 24px;
        width: fit-content;
        margin: 0 auto;
    }

    /* ปุ่มทรงแคปซูลหลัก */
    .stButton > button {
        background: linear-gradient(180deg, #2484E6 0%, #1565C0 100%) !important;
        color: #FFFFFF !important;
        border: none !important;
        border-radius: 999px !important;
        font-weight: 600 !important;
        font-size: 1rem !important;
        padding: 0.65rem 1.2rem !important;
        box-shadow: 0 4px 10px rgba(21, 101, 192, 0.25) !important;
        transition: all 0.2s ease !important;
    }
    .stButton > button:hover {
        transform: translateY(-1px);
        box-shadow: 0 6px 14px rgba(21, 101, 192, 0.35) !important;
    }

    /* ปรับกล่อง Checkbox ในหน้าเลือกบทเรียนให้เหมือนการ์ด */
    div[data-testid="stCheckbox"] {
        background-color: #FFFFFF;
        border: 1.8px solid #B8D4EE;
        border-radius: 12px;
        padding: 12px 14px;
        margin-bottom: 10px;
        box-shadow: 0 2px 5px rgba(37, 94, 148, 0.05);
    }
    div[data-testid="stCheckbox"] label p {
        font-weight: 600 !important;
        font-size: 0.96rem !important;
        color: #1B365D !important;
    }

    /* ปรับตัวเลือก Radio ในแบบทดสอบ */
    div[data-testid="stRadio"] > label {
        font-weight: 600 !important;
        color: #1B365D !important;
        font-size: 0.95rem !important;
    }
    div[data-testid="stRadio"] div[role="radiogroup"] label {
        font-size: 0.9rem !important;
        color: #2A4365 !important;
        padding: 2px 0;
    }
</style>
""",
    unsafe_allow_html=True,
)

# --- คลังเนื้อหา 3 บทเรียน และแบบทดสอบ ---
LESSONS = {
    "บทที่ 1: พื้นฐานการแบ่งเซลล์": {
        "icon": "📖",
        "pages": [
            (
                "การแบ่งเซลล์ (Cell Division) คือกระบวนการเพิ่มจำนวนเซลล์เพื่อการเจริญเติบโต ซ่อมแซมส่วนที่สึกหรอ และสร้างเซลล์สืบพันธุ์",
                "🔬",
            ),
            (
                "โครโมโซมประกอบด้วย DNA และโปรตีน โดยเซลล์ร่างกายของมนุษย์มี 46 แท่ง (2n) และเซลล์สืบพันธุ์มี 23 แท่ง (n)",
                "🧬",
            ),
            (
                "การแบ่งเซลล์มี 2 รูปแบบหลัก ได้แก่ ไมโทซิส (Mitosis) สำหรับเซลล์ร่างกาย และไมโอซิส (Meiosis) สำหรับเซลล์สืบพันธุ์",
                "📊",
            ),
        ],
        "quiz": [
            {
                "q": "คำถามข้อที่ 1: ข้อใดคือวัตถุประสงค์หลักของการแบ่งเซลล์?",
                "options": [
                    "ก. การเจริญเติบโตและซ่อมแซมเซลล์",
                    "ข. การสร้างพลังงานให้เซลล์อย่างเดียว",
                    "ค. การขับถ่ายของเสียออกจากนิวเคลียส",
                ],
                "answer": "ก. การเจริญเติบโตและซ่อมแซมเซลล์",
            },
            {
                "q": "คำถามข้อที่ 2: เซลล์ร่างกายของมนุษย์ (2n) มีโครโมโซมกี่แท่ง?",
                "options": ["ก. 23 แท่ง", "ข. 46 แท่ง", "ค. 92 แท่ง"],
                "answer": "ข. 46 แท่ง",
            },
            {
                "q": "คำถามข้อที่ 3: การแบ่งเซลล์แบบใดใช้สร้างเซลล์สืบพันธุ์?",
                "options": ["ก. ไมโทซิส", "ข. ไมโอซิส", "ค. ไบนารีฟิชชัน"],
                "answer": "ข. ไมโอซิส",
            },
        ],
    },
    "บทที่ 2: การแบ่งเซลล์แบบไมโทซิส": {
        "icon": "💡",
        "pages": [
            (
                "ระยะโพรเฟส (Prophase): โครมาทินขดตัวเป็นแท่งโครโมโซม เยื่อหุ้มนิวเคลียสสลายตัว และเริ่มสร้างเส้นใยสปินเดิล",
                "1️⃣",
            ),
            (
                "ระยะเมทาเฟส (Metaphase): โครโมโซมมาเรียงตัวบริเวณกึ่งกลางเซลล์ เหมาะแก่การศึกษารูปร่างและนับจำนวนมากที่สุด",
                "2️⃣",
            ),
            (
                "ระยะแอนาเฟสและเทโลเฟส: ซิสเตอร์โครมาทิดแยกไปขั้วเซลล์ จากนั้นสร้างเยื่อหุ้มนิวเคลียสใหม่ ได้เซลล์ใหม่ 2 เซลล์ (2n)",
                "3️⃣",
            ),
        ],
        "quiz": [
            {
                "q": "คำถามข้อที่ 1: ระยะใดที่โครโมโซมเรียงตัวอยู่กึ่งกลางเซลล์?",
                "options": ["ก. Prophase", "ข. Metaphase", "ค. Anaphase"],
                "answer": "ข. Metaphase",
            },
            {
                "q": "คำถามข้อที่ 2: เมื่อสิ้นสุดไมโทซิสจะได้เซลล์ใหม่กี่เซลล์?",
                "options": ["ก. 2 เซลล์ (2n)", "ข. 4 เซลล์ (n)", "ค. 2 เซลล์ (n)"],
                "answer": "ก. 2 เซลล์ (2n)",
            },
            {
                "q": "คำถามข้อที่ 3: ซิสเตอร์โครมาทิดแยกออกจากกันในระยะใด?",
                "options": ["ก. Prophase", "ข. Metaphase", "ค. Anaphase"],
                "answer": "ค. Anaphase",
            },
        ],
    },
    "บทที่ 3: การแบ่งเซลล์แบบไมโอซิส": {
        "icon": "⭐",
        "pages": [
            (
                "ไมโอซิส (Meiosis) เป็นการแบ่งเซลล์ 2 รอบ เพื่อลดจำนวนโครโมโซมลงครึ่งหนึ่ง (2n → n) สำหรับสร้างไข่และอสุจิ",
                "🧪",
            ),
            (
                "ไมโอซิส I (Prophase I): เกิดปรากฏการณ์ Crossing over แลกเปลี่ยนชิ้นส่วนโครโมโซม ทำให้เกิดความหลากหลายทางพันธุกรรม",
                "🔄",
            ),
            (
                "เมื่อจบไมโอซิส II จะได้เซลล์สืบพันธุ์ทั้งหมด 4 เซลล์ ที่มีจำนวนโครโมโซมเท่ากับ n และมีพันธุกรรมแตกต่างกัน",
                "✨",
            ),
        ],
        "quiz": [
            {
                "q": "คำถามข้อที่ 1: Crossing over เกิดขึ้นในระยะใด?",
                "options": ["ก. Prophase I", "ข. Metaphase I", "ค. Anaphase II"],
                "answer": "ก. Prophase I",
            },
            {
                "q": "คำถามข้อที่ 2: จบกระบวนการไมโอซิสจะได้เซลล์ใหม่กี่เซลล์?",
                "options": ["ก. 2 เซลล์ (2n)", "ข. 4 เซลล์ (n)", "ค. 4 เซลล์ (2n)"],
                "answer": "ข. 4 เซลล์ (n)",
            },
            {
                "q": "คำถามข้อที่ 3: ความแตกต่างสำคัญระหว่างไมโทซิสกับไมโอซิสคือ?",
                "options": [
                    "ก. ไมโอซิสลดจำนวนโครโมโซมลงครึ่งหนึ่ง",
                    "ข. ไมโทซิสแบ่งตัว 2 รอบเสมอ",
                    "ค. ไมโอซิสใช้ซ่อมแซมบาดแผล",
                ],
                "answer": "ก. ไมโอซิสลดจำนวนโครโมโซมลงครึ่งหนึ่ง",
            },
        ],
    },
}

PASS_RATIO = 0.6  # เกณฑ์ผ่าน 60% (ต้องตอบถูกอย่างน้อย 2 จาก 3 ข้อ)

# --- จัดการ State ---
if "page" not in st.session_state:
    st.session_state.page = "home"  # home, study, pass, fail
if "topic" not in st.session_state:
    st.session_state.topic = list(LESSONS.keys())[0]
if "study_page" not in st.session_state:
    st.session_state.study_page = 0
if "score" not in st.session_state:
    st.session_state.score = 0
if "total" not in st.session_state:
    st.session_state.total = 3

def go_to(page, topic=None):
    st.session_state.page = page
    if topic is not None:
        st.session_state.topic = topic
        st.session_state.study_page = 0
    st.rerun()

# ==========================================
# 1. หน้าเลือกเนื้อหาการเรียนรู้
# ==========================================
if st.session_state.page == "home":
    st.markdown(
        '<div class="top-banner">📖 เลือกเนื้อหาการเรียนรู้</div>',
        unsafe_allow_html=True,
    )

    st.markdown(
        '<div class="pill-center-wrap"><span class="pill-badge">บทเรียนทั้งหมด</span></div>',
        unsafe_allow_html=True,
    )

    # กล่องรวมรายการบทเรียน
    with st.container():
        st.markdown('<div style="height: 8px;"></div>', unsafe_allow_html=True)
        selected_topic = None
        for idx, (title, info) in enumerate(LESSONS.items()):
            checked = st.checkbox(
                f"{info['icon']}  {title}",
                value=(st.session_state.topic == title),
                key=f"chk_{idx}",
            )
            if checked:
                selected_topic = title

        st.markdown('<div style="height: 10px;"></div>', unsafe_allow_html=True)

    if st.button("📖 เริ่มศึกษาเนื้อหา", use_container_width=True):
        if selected_topic:
            go_to("study", selected_topic)
        else:
            st.warning("กรุณาเลือกบทเรียนอย่างน้อย 1 บทก่อนเริ่มศึกษาครับ")

# ==========================================
# 2. หน้าศึกษาเนื้อหาและแบบทดสอบ
# ==========================================
elif st.session_state.page == "study":
    topic = st.session_state.topic
    data = LESSONS[topic]
    pages = data["pages"]
    cur_idx = st.session_state.study_page
    content_text, content_icon = pages[cur_idx]

    st.markdown(
        '<div class="top-banner">📝 ศึกษาเนื้อหาและแบบทดสอบ</div>',
        unsafe_allow_html=True,
    )

    # --- ส่วนที่ 1: กล่องเนื้อหาบทเรียน ---
    st.markdown(
        '<div class="pill-left-wrap"><span class="pill-badge">เนื้อหาบทเรียน</span></div>',
        unsafe_allow_html=True,
    )
    st.markdown(
        f"""
        <div class="blue-box">
            <div style="font-size: 0.85rem; font-weight: 600; color: #255E94; margin-bottom: 6px;">{topic}</div>
            <div class="lesson-flex">
                <div class="lesson-text">{content_text}</div>
                <div class="lesson-side">
                    <div class="lesson-side-icon">{content_icon}</div>
                    <div class="lesson-page-num">หน้า {cur_idx + 1}/{len(pages)}</div>
                </div>
            </div>
        </div>
        """,
        unsafe_allow_html=True,
    )

    # ปุ่มเปลี่ยนหน้าเนื้อหา (ย้อนกลับ / ถัดไป)
    nav1, nav2 = st.columns(2)
    with nav1:
        if cur_idx > 0:
            if st.button("⬅️ หน้าก่อนหน้า", use_container_width=True, key="prev_p"):
                st.session_state.study_page -= 1
                st.rerun()
    with nav2:
        if cur_idx < len(pages) - 1:
            if st.button("หน้าถัดไป ➡️", use_container_width=True, key="next_p"):
                st.session_state.study_page += 1
                st.rerun()

    st.markdown('<div style="height: 10px;"></div>', unsafe_allow_html=True)

    # --- ส่วนที่ 2: กล่องแบบทดสอบ ---
    st.markdown(
        '<div class="pill-left-wrap"><span class="pill-badge">แบบทดสอบ</span></div>',
        unsafe_allow_html=True,
    )

    user_answers = {}
    with st.container():
        st.markdown('<div class="blue-box" style="padding-bottom: 8px;">', unsafe_allow_html=True)
        for idx, item in enumerate(data["quiz"]):
            user_answers[idx] = st.radio(
                item["q"],
                item["options"],
                index=None,
                key=f"q_{topic}_{idx}",
            )
            st.markdown('<div style="height: 6px;"></div>', unsafe_allow_html=True)
        st.markdown("</div>", unsafe_allow_html=True)

    if st.button("☑️ ส่งคำตอบ", use_container_width=True):
        if any(ans is None for ans in user_answers.values()):
            st.warning("กรุณาเลือกคำตอบให้ครบทุกข้อก่อนกดส่งคำตอบครับ")
        else:
            score = sum(
                1
                for idx, item in enumerate(data["quiz"])
                if user_answers[idx] == item["answer"]
            )
            total = len(data["quiz"])
            st.session_state.score = score
            st.session_state.total = total

            if score / total >= PASS_RATIO:
                go_to("pass")
            else:
                go_to("fail")

# ==========================================
# 3. หน้าผลลัพธ์: สอบผ่านแล้ว
# ==========================================
elif st.session_state.page == "pass":
    st.balloons()
    st.markdown(
        """
        <div class="top-banner-pass">
            <div class="banner-icon">🏆</div>
            <div class="banner-title">ยินดีด้วย! สอบผ่านแล้ว ✨</div>
        </div>
        """,
        unsafe_allow_html=True,
    )

    st.markdown(
        f"""
        <div class="result-card">
            <div class="result-row">⭐ คะแนนที่ได้ :</div>
            <div class="score-pill">{st.session_state.score} / {st.session_state.total} คะแนน</div>
        </div>
        <div class="result-card">
            <div class="result-row">🎖️ ผลการทดสอบ :</div>
            <div class="status-pill-pass">✓ ผ่านเกณฑ์</div>
        </div>
        """,
        unsafe_allow_html=True,
    )

    if st.button("🏠 เลือกบทเรียนอื่น", use_container_width=True):
        go_to("home")

# ==========================================
# 4. หน้าผลลัพธ์: ยังไม่ผ่านเกณฑ์
# ==========================================
elif st.session_state.page == "fail":
    st.markdown(
        """
        <div class="top-banner-fail">
            <div class="banner-icon">📖</div>
            <div class="banner-title">⚠️ ยังไม่ผ่านเกณฑ์ 👍</div>
        </div>
        """,
        unsafe_allow_html=True,
    )

    st.markdown(
        f"""
        <div class="result-card">
            <div class="result-row">⭐ คะแนนที่ได้ :</div>
            <div class="score-pill">{st.session_state.score} / {st.session_state.total} คะแนน</div>
        </div>
        <div class="result-card">
            <div class="result-row">⚠️ ผลการทดสอบ :</div>
            <div class="status-pill-fail">ไม่ผ่านเกณฑ์</div>
        </div>
        """,
        unsafe_allow_html=True,
    )

    if st.button("↩️ กลับไปศึกษาเนื้อหาใหม่", use_container_width=True):
        st.session_state.study_page = 0
        go_to("study")

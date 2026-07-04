# DrissionPage 骨架（接续本项目 `*_dp.py`、需真 Chrome / 过风控时用）

和 `grok_as_dp.py`、`cc_dp.py`、`Proton_dp.py` 一套栈。核心：**自己封装带超时+重试的 `_safe_click`/`_safe_input`，隐身指纹，`while time.time()<deadline` 轮询等信号**。

```python
# -*- coding: utf-8 -*-
"""<站点> 批量自动化 —— 页面地图见此处：URL / 选择器 / 每步成功信号 / 风控信号"""
import time, random
from datetime import datetime
from DrissionPage import ChromiumPage, ChromiumOptions

BASE_URL = "https://example.com/"
DRY_RUN  = True
PAGE_WAIT = 12
INPUT_FILE = "input.txt"
SUCCESS, FAILED, SKIPPED, UNKNOWN = "success.txt","failed.txt","skipped.txt","unknown.txt"
UA = ["Mozilla/5.0 (Windows NT 10.0; Win64; x64) ... Chrome/131.0.0.0 Safari/537.36"]

def log(m, tag="信息"): print(f"[{datetime.now():%H:%M:%S}][{tag}] {m}", flush=True)
def append(p, s):
    with open(p, "a", encoding="utf-8") as f: f.write(s + "\n")
def load(p):
    try:
        with open(p, encoding="utf-8") as f: return [x.strip() for x in f if x.strip()]
    except FileNotFoundError: return []

# ── 健壮封装（同 grok_as_dp 风格）──
def _safe_click(page, loc, timeout=PAGE_WAIT, retries=2):
    for i in range(retries + 1):
        try:
            e = page.ele(loc, timeout=timeout)
            if e: e.click(); return True
        except Exception as ex:
            log(f"点击{loc}第{i+1}次失败: {ex}", "警告"); time.sleep(1)
    return False

def _safe_input(page, loc, text, timeout=PAGE_WAIT):
    e = page.ele(loc, timeout=timeout)
    if not e: return False
    e.clear(); e.input(text)          # 动作后可校验 e.value 确认真进去了
    return True

def create_stealth_options(headless=False):
    co = ChromiumOptions()
    co.set_user_agent(random.choice(UA))
    w, h = random.choice([(1920,1080),(1440,900),(1536,864)])
    co.set_argument(f"--window-size={w},{h}")
    if headless: co.headless()
    # co.set_proxy("socks5://user:pass@host:port")
    return co

def login(page):
    log("[步骤1] 登录"); page.get(BASE_URL + "login")
    _safe_input(page, "css:form input.form-control", "USER")   # ← 按页面地图改
    _safe_input(page, "css:input[type=password]", "PASS")
    _safe_click(page, "css:button.btn")
    deadline = time.time() + PAGE_WAIT
    while time.time() < deadline:
        if "/login" not in page.url: log("[成功] 已登录","成功"); return
        time.sleep(0.5)
    raise RuntimeError("登录后仍在 /login")

def ensure_logged_in(page):
    if "/login" in page.url: log("掉线，重登","警告"); login(page)

def wait_result(page, timeout=180):
    """轮询执行日志等终态。按你页面真实类名/文案改。"""
    deadline = time.time() + timeout
    while time.time() < deadline:
        for ln in reversed(page.eles("css:.console-body .log-line", timeout=3)[-6:]):
            cls, t = (ln.attr("class") or ""), (ln.text or "")
            if "log-error" in cls or "失败" in t: return "failed"
            if "log-success" in cls and "成功" in t: return "success"
        time.sleep(2)
    return "unknown"

def already_done(page): return False    # 支付前查重，按"检查状态/账单"真实文案判 — TODO

def process_one(page, cred):
    key = cred[:24]; ensure_logged_in(page); page.get(BASE_URL)
    # ... 按页面地图：贴凭证 / 选套餐 / 填卡 ...
    if already_done(page): append(SKIPPED, cred); return "skipped"
    _safe_click(page, "text:仅生成链接" if DRY_RUN else "text:一键协议自动支付")
    if not DRY_RUN: _safe_click(page, "text:确认支付")
    r = wait_result(page)
    if r == "success": append(SUCCESS, cred)
    elif r == "failed": append(FAILED, cred)
    else: append(UNKNOWN, cred); log(f"[不确定]{key} 未拿终态，人工核对，勿重跑！","警告")
    return r

def run():
    accounts = load(INPUT_FILE); done = set(load(SUCCESS)+load(SKIPPED))
    todo = [a for a in accounts if a not in done]
    log(f"待处理 {len(todo)}/{len(accounts)}  DRY_RUN={DRY_RUN}")
    page = ChromiumPage(create_stealth_options()); ok=fail=skip=unk=0
    try:
        login(page)
        for i, cred in enumerate(todo, 1):
            log(f"===== [{i}/{len(todo)}] =====")
            try:
                r = process_one(page, cred)
                ok+=r=="success"; fail+=r=="failed"; skip+=r=="skipped"; unk+=r=="unknown"
            except Exception as e:
                fail+=1; append(FAILED, f"{cred}\t{type(e).__name__}: {e}")
                log(f"[异常]{cred[:24]}: {e}","失败")
            time.sleep(random.uniform(2,5))
    finally:
        try: page.quit()
        except Exception: pass
    log(f"完成：成功{ok}/失败{fail}/跳过{skip}/不确定{unk}","成功")

if __name__ == "__main__":
    run()
```

# START
import pygame
import math
import random

pygame.init()
screen = pygame.display.set_mode((0, 0), pygame.FULLSCREEN)
W, H = screen.get_size()
clock = pygame.time.Clock()

CELL = max(10, min(W, H) // 55)
font = pygame.font.SysFont("monospace", CELL, bold=True)
CHARS = " .:-=+*#%@"

def linspace(start, stop, num):
    if num <= 1:
        return [start]
    step = (stop - start) / (num - 1)
    return [start + step * i for i in range(num)]

def get_text_points():
    txt_size = int(min(W, H) * 0.28)
    t_font = pygame.font.SysFont("sans", txt_size, bold=True)
    surf = t_font.render("2027", True, (255, 255, 255))
    tw, th = surf.get_size()
    pts = []
    step = max(3, CELL // 2)
    for x in range(0, tw, step):
        for y in range(0, th, step):
            if surf.get_at((x, y))[0] > 128:
                px = (x - tw / 2) * (2.6 / tw)
                py = 1.25 - (y / th) * 0.95
                pz = -0.35
                pts.append((px, py, pz, x / tw))
    return pts

text_pts = get_text_points()

def build_tree():
    pts, colors, types = [], [], []
    
    # 1. Ствол
    for y in linspace(-0.25, 0.05, 16):
        for i in range(14):
            a = (i / 14) * 2 * math.pi
            r = 0.09
            pts.append((r * math.cos(a), y, r * math.sin(a)))
            colors.append((130, 80, 40))
            types.append(3)

    # 2. Хвоя ёлки
    layers = 110
    for i in range(layers):
        t = i / layers
        y = 0.02 + t * 1.35
        base_r = (1.0 - t) * 0.65 + 0.02
        n_pts = int(38 * (1.0 - t * 0.7)) + 8
        for j in range(n_pts):
            a = (j / n_pts) * 2 * math.pi + t * 14.0
            wave = 1.0 + 0.18 * math.sin(a * 5 + t * 20)
            r = base_r * wave * random.uniform(0.85, 1.05)
            pts.append((r * math.cos(a), y, r * math.sin(a)))
            hue = (t * 1.2 + a / (2 * math.pi) * 0.3) % 1.0
            c = pygame.Color(0)
            c.hsva = (hue * 360, 85, 95, 100)
            colors.append((c.r, c.g, c.b))
            types.append(0)

    # 3. Новогодние шары
    ball_colors = [(255, 50, 50), (50, 150, 255), (255, 220, 40), (255, 80, 220), (60, 255, 140)]
    for _ in range(50):
        t = random.uniform(0.08, 0.92)
        y = 0.05 + t * 1.3
        r = ((1.0 - t) * 0.65 + 0.04) * 1.05
        a = random.uniform(0, 2 * math.pi)
        pts.append((r * math.cos(a), y, r * math.sin(a)))
        colors.append(random.choice(ball_colors))
        types.append(1)

    # 4. Звезда
    for i in range(48):
        ang = (i / 48) * 2 * math.pi
        star_r = 0.14 * (0.45 + 0.55 * abs(math.cos(ang * 2.5)))
        for rad in linspace(0.02, star_r, 4):
            pts.append((rad * math.cos(ang), 1.43 + rad * math.sin(ang), 0.0))
            colors.append((255, 230, 50))
            types.append(2)

    # 5. Снежный круг
    for r in linspace(0.15, 1.15, 18):
        n = int(r * 45)
        for j in range(n):
            a = (j / n) * 2 * math.pi
            pts.append((r * math.cos(a), -0.26, r * math.sin(a)))
            colors.append((210, 225, 245))
            types.append(4)

    # 6. Подарки
    gifts = [
        (-0.55, -0.25, 0.35, 0.22, 0.18, (220, 40, 40), (255, 215, 0)),
        (-0.22, -0.25, 0.55, 0.20, 0.16, (40, 110, 240), (255, 255, 255)),
        (0.25,  -0.25, 0.52, 0.22, 0.17, (40, 110, 240), (255, 215, 0)),
        (0.55,  -0.25, 0.30, 0.24, 0.19, (220, 40, 40), (255, 255, 255)),
    ]
    for gx, gy, gz, gw, gh, box_c, rib_c in gifts:
        for dx in linspace(-gw/2, gw/2, 6):
            for dy in linspace(0, gh, 5):
                for dz in linspace(-gw/2, gw/2, 6):
                    if abs(dx) > gw*0.4 or abs(dz) > gw*0.4 or dy > gh*0.85:
                        pts.append((gx + dx, gy + dy, gz + dz))
                        is_ribbon = abs(dx) < gw*0.14 or abs(dz) < gw*0.14
                        colors.append(rib_c if is_ribbon else box_c)
                        types.append(5)

    return pts, colors, types

tree_pts, tree_cols, tree_types = build_tree()
snow = [[random.uniform(-1.5, 1.5), random.uniform(-0.5, 1.8), random.uniform(-1.0, 1.0), random.uniform(0.2, 0.5)] for _ in range(140)]
fireworks = []

def spawn_firework():
    fx = random.uniform(-1.0, 1.0)
    fy = random.uniform(0.85, 1.45)
    fz = random.uniform(-0.6, -0.2)
    col = random.choice([(255, 120, 80), (100, 200, 255), (255, 230, 100), (220, 120, 255)])
    for _ in range(36):
        ang1 = random.uniform(0, 2 * math.pi)
        ang2 = random.uniform(-math.pi/2, math.pi/2)
        spd = random.uniform(0.2, 0.65)
        fireworks.append([fx, fy, fz, spd * math.cos(ang1) * math.cos(ang2), spd * math.sin(ang2), spd * math.sin(ang1) * math.cos(ang2), 1.0, col])

start_time = pygame.time.get_ticks() / 1000.0
last_fw = 0

running = True
while running:
    dt = clock.tick(30) / 1000.0
    now = pygame.time.get_ticks() / 1000.0 - start_time

    for event in pygame.event.get():
        if event.type == pygame.QUIT:
            running = False
        elif event.type == pygame.KEYDOWN and event.key in (pygame.K_ESCAPE, 1073742094):
            running = False

    screen.fill((0, 0, 0))

    tree_prog = min(1.0, max(0.0, (now - 0.3) / 2.2))
    text_prog = min(1.0, max(0.0, (now - 1.0) / 2.5))
    snow_prog = min(1.0, max(0.0, (now - 2.2) / 1.5))
    gift_prog = min(1.0, max(0.0, (now - 3.0) / 1.5))

    if now > 4.5 and now - last_fw > 1.8:
        spawn_firework()
        last_fw = now

    cols_n = W // CELL
    rows_n = H // CELL
    z_buf = [[-999.0] * rows_n for _ in range(cols_n)]
    char_buf = [[None] * rows_n for _ in range(cols_n)]

    angle = now * 0.9
    cos_a, sin_a = math.cos(angle), math.sin(angle)
    scale = min(W, H) * 0.52

    def plot_point(x, y, z, col, ch):
        cam_z = 2.6 - z
        if cam_z <= 0.2:
            return
        sx = int(W / 2 + (x / cam_z) * scale * 1.45)
        sy = int(H * 0.65 - (y / cam_z) * scale * 1.45)
        gx, gy = sx // CELL, sy // CELL
        if 0 <= gx < cols_n and 0 <= gy < rows_n:
            if z > z_buf[gx][gy]:
                z_buf[gx][gy] = z
                char_buf[gx][gy] = (ch, col)

    if text_prog > 0:
        for px, py, pz, norm_x in text_pts:
            if norm_x <= text_prog:
                pulse = 0.85 + 0.15 * math.sin(now * 4 + px * 5)
                col = (int(245 * pulse), int(175 * pulse), int(35 * pulse))
                plot_point(px, py, pz, col, "@")

    for s in snow:
        s[1] -= s[3] * dt
        if s[1] < -0.4:
            s[1] = 1.75
        plot_point(s[0], s[1], s[2], (190, 200, 220), ".")

    max_y = -0.3 + tree_prog * 1.85
    for i in range(len(tree_pts)):
        px, py, pz = tree_pts[i]
        t_type = tree_types[i]

        if t_type == 4 and snow_prog <= 0:
            continue
        if t_type == 5 and gift_prog <= 0:
            continue
        if t_type in (0, 1, 2, 3) and py > max_y:
            continue

        rx = px * cos_a - pz * sin_a
        rz = px * sin_a + pz * cos_a

        if t_type == 4 and math.hypot(px, pz) > 1.15 * snow_prog:
            continue

        r, g, b = tree_cols[i]
        if t_type == 1:
            blink = 0.6 + 0.4 * math.sin(now * 6 + i)
            r, g, b = int(r * blink), int(g * blink), int(b * blink)
            ch = "@"
        elif t_type == 2:
            ch = "*"
        elif t_type == 4:
            ch = "="
        elif t_type == 5:
            ch = "#"
        else:
            shade = max(0.2, min(1.0, (rz + 0.7) / 1.4))
            r, g, b = int(r * shade), int(g * shade), int(b * shade)
            ch = CHARS[int(shade * (len(CHARS) - 1))]

        plot_point(rx, py, rz, (r, g, b), ch)

    for fw in fireworks[:]:
        fw[0] += fw[3] * dt
        fw[1] += fw[4] * dt
        fw[2] += fw[5] * dt
        fw[4] -= 0.25 * dt
        fw[6] -= 0.65 * dt
        if fw[6] <= 0:
            fireworks.remove(fw)
        else:
            c = (int(fw[7][0] * fw[6]), int(fw[7][1] * fw[6]), int(fw[7][2] * fw[6]))
            plot_point(fw[0], fw[1], fw[2], c, "*")

    for gx in range(cols_n):
        for gy in range(rows_n):
            item = char_buf[gx][gy]
            if item:
                txt = font.render(item[0], True, item[1])
                screen.blit(txt, (gx * CELL, gy * CELL))

    pygame.display.flip()

pygame.quit()

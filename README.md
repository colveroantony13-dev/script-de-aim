import sys
import math
import random
from PyQt5.QtWidgets import (QApplication, QMainWindow, QWidget, QVBoxLayout, 
                             QHBoxLayout, QPushButton, QLabel, QFrame, 
                             QSlider, QGridLayout, QGroupBox)
from PyQt5.QtCore import Qt, QTimer, QPointF, QRectF, QPropertyAnimation, pyqtProperty
from PyQt5.QtGui import QPainter, QPen, QBrush, QColor, QFont, QPainterPath, QLinearGradient

class Tornado:
    """Classe que representa o tornado"""
    def __init__(self, x, y):
        self.x = x
        self.y = y
        self.radius = 40
        self.trail = []  # Histórico de posições para a trajetória
        self.max_trail = 100
        self.angle = 0
        self.speed_x = random.uniform(-2, 2)
        self.speed_y = random.uniform(-2, 2)
        
    def update(self, width, height):
        """Atualiza a posição do tornado"""
        self.x += self.speed_x
        self.y += self.speed_y
        
        # Adiciona movimento circular suave
        self.angle += 0.05
        self.x += math.sin(self.angle) * 0.5
        self.y += math.cos(self.angle * 0.7) * 0.5
        
        # Mantém dentro dos limites da tela
        self.x = max(self.radius, min(width - self.radius, self.x))
        self.y = max(self.radius, min(height - self.radius, self.y))
        
        # Atualiza trajetória
        self.trail.append(QPointF(self.x, self.y))
        if len(self.trail) > self.max_trail:
            self.trail.pop(0)
    
    def calculate_distance(self, mouse_x, mouse_y):
        """Calcula a distância do mouse até o tornado"""
        dx = self.x - mouse_x
        dy = self.y - mouse_y
        return math.sqrt(dx*dx + dy*dy)

class TornadoWidget(QWidget):
    """Widget personalizado para desenhar o tornado e ESP"""
    def __init__(self, parent=None):
        super().__init__(parent)
        self.tornado = Tornado(400, 300)
        self.esp_enabled = True
        self.mouse_pos = QPointF(0, 0)
        self.setMinimumSize(800, 600)
        self.setStyleSheet("background-color: #1a1a2e;")
        
        # Timer para animação
        self.timer = QTimer()
        self.timer.timeout.connect(self.update_animation)
        self.timer.start(16)  # ~60 FPS
        
    def update_animation(self):
        """Atualiza a animação do tornado"""
        self.tornado.update(self.width(), self.height())
        self.update()  # Força redesenho
        
    def set_mouse_position(self, x, y):
        """Atualiza a posição do mouse"""
        self.mouse_pos = QPointF(x, y)
        self.update()
        
    def paintEvent(self, event):
        """Desenha o tornado e elementos ESP"""
        painter = QPainter(self)
        painter.setRenderHint(QPainter.Antialiasing)
        
        # Desenha fundo gradiente
        gradient = QLinearGradient(0, 0, self.width(), self.height())
        gradient.setColorAt(0, QColor(26, 26, 46))
        gradient.setColorAt(1, QColor(46, 46, 66))
        painter.fillRect(self.rect(), gradient)
        
        # Desenha trajetória do tornado (sempre visível quando ESP ativado)
        if self.esp_enabled and len(self.tornado.trail) > 1:
            self.draw_trajectory(painter)
        
        # Desenha o tornado
        self.draw_tornado(painter)
        
        # Desenha elementos ESP
        if self.esp_enabled:
            self.draw_esp_elements(painter)
            
    def draw_tornado(self, painter):
        """Desenha o tornado com efeitos visuais"""
        # Desenha o efeito de espiral do tornado
        for i in range(5):
            radius = self.tornado.radius - i * 8
            if radius > 0:
                alpha = 200 - i * 30
                color = QColor(100, 150, 255, alpha)
                painter.setPen(QPen(color, 2))
                painter.setBrush(QBrush(color, Qt.NoBrush))
                
                # Cria caminho espiral
                path = QPainterPath()
                path.addEllipse(QPointF(self.tornado.x, self.tornado.y), radius, radius)
                painter.drawPath(path)
        
        # Desenha o núcleo do tornado
        gradient = QLinearGradient(self.tornado.x - 20, self.tornado.y - 20,
                                   self.tornado.x + 20, self.tornado.y + 20)
        gradient.setColorAt(0, QColor(80, 180, 255))
        gradient.setColorAt(1, QColor(50, 100, 200))
        painter.setBrush(QBrush(gradient))
        painter.setPen(QPen(QColor(150, 200, 255), 2))
        painter.drawEllipse(QPointF(self.tornado.x, self.tornado.y), 
                           self.tornado.radius // 2, self.tornado.radius // 2)
        
    def draw_trajectory(self, painter):
        """Desenha a trajetória do tornado"""
        if len(self.tornado.trail) < 2:
            return
            
        # Configura o pincel para a trajetória
        pen = QPen()
        pen.setWidth(3)
        
        # Desenha a linha da trajetória
        for i in range(len(self.tornado.trail) - 1):
            # Gradiente de cor baseado na posição na trajetória
            progress = i / len(self.tornado.trail)
            color = QColor(100, 200, 255, int(150 * progress))
            pen.setColor(color)
            painter.setPen(pen)
            painter.drawLine(self.tornado.trail[i], self.tornado.trail[i + 1])
        
        # Desenha pontos indicadores na trajetória
        painter.setPen(QPen(QColor(150, 220, 255), 2))
        painter.setBrush(QBrush(QColor(100, 150, 255, 100)))
        for i, point in enumerate(self.tornado.trail[::10]):  # Desenha a cada 10 pontos
            painter.drawEllipse(point, 3, 3)
            
    def draw_esp_elements(self, painter):
        """Desenha os elementos do ESP"""
        # Calcula distância até o mouse
        distance = self.tornado.calculate_distance(self.mouse_pos.x(), self.mouse_pos.y())
        
        # Desenha o contorno verde (borda)
        pen = QPen()
        pen.setWidth(3)
        pen.setColor(QColor(0, 255, 0))
        
        # Efeito de pulsação na borda
        pulse = abs(math.sin(self.timer.interval() / 1000 * math.pi * 2)) * 50 + 100
        pen.setStyle(Qt.DashLine if pulse > 130 else Qt.SolidLine)
        painter.setPen(pen)
        painter.setBrush(QBrush(Qt.NoBrush))
        
        # Desenha círculo de contorno
        outline_radius = self.tornado.radius + 10
        painter.drawEllipse(QPointF(self.tornado.x, self.tornado.y), 
                           outline_radius, outline_radius)
        
        # Desenha marcadores de direção
        for angle in range(0, 360, 45):
            rad = math.radians(angle)
            x = self.tornado.x + (outline_radius + 5) * math.cos(rad)
            y = self.tornado.y + (outline_radius + 5) * math.sin(rad)
            painter.drawLine(QPointF(x, y), QPointF(self.tornado.x, self.tornado.y))
        
        # Exibe a distância
        distance_text = f"Distância: {distance:.1f} px"
        font = QFont("Arial", 14, QFont.Bold)
        painter.setFont(font)
        painter.setPen(QColor(0, 255, 0))
        
        # Fundo semi-transparente para o texto
        text_rect = painter.boundingRect(QRectF(10, 10, 300, 50), 
                                         Qt.AlignLeft, distance_text)
        painter.fillRect(text_rect, QColor(0, 0, 0, 150))
        painter.drawText(10, 35, distance_text)
        
        # Exibe a velocidade do tornado
        speed = math.sqrt(self.tornado.speed_x**2 + self.tornado.speed_y**2)
        speed_text = f"Velocidade: {speed:.1f} px/s"
        painter.drawText(10, 70, speed_text)
        
        # Efeito de mira no mouse
        painter.setPen(QPen(QColor(255, 100, 100), 2))
        painter.drawLine(QPointF(self.mouse_pos.x() - 20, self.mouse_pos.y()),
                        QPointF(self.mouse_pos.x() + 20, self.mouse_pos.y()))
        painter.drawLine(QPointF(self.mouse_pos.x(), self.mouse_pos.y() - 20),
                        QPointF(self.mouse_pos.x(), self.mouse_pos.y() + 20))
        painter.drawEllipse(self.mouse_pos, 10, 10)

class ModernButton(QPushButton):
    """Botão moderno com animação"""
    def __init__(self, text, parent=None):
        super().__init__(text, parent)
        self.setStyleSheet("""
            QPushButton {
                background-color: qlineargradient(x1: 0, y1: 0, x2: 0, y2: 1,
                                                  stop: 0 #4CAF50, stop: 1 #45a049);
                border: none;
                color: white;
                padding: 12px 24px;
                font-size: 16px;
                font-weight: bold;
                border-radius: 8px;
                min-width: 150px;
            }
            QPushButton:hover {
                background-color: qlineargradient(x1: 0, y1: 0, x2: 0, y2: 1,
                                                  stop: 0 #45a049, stop: 1 #3d8b40);
            }
            QPushButton:pressed {
                background-color: qlineargradient(x1: 0, y1: 0, x2: 0, y2: 1,
                                                  stop: 0 #3d8b40, stop: 1 #357a38);
            }
        """)
        
        # Animação de clique
        self.animation = QPropertyAnimation(self, b"geometry")
        self.animation.setDuration(100)
        
    def mousePressEvent(self, event):
        super().mousePressEvent(event)
        self.animation.setStartValue(self.geometry())
        self.animation.setEndValue(self.geometry().adjusted(2, 2, -2, -2))
        self.animation.start()
        
    def mouseReleaseEvent(self, event):
        super().mouseReleaseEvent(event)
        self.animation.setStartValue(self.geometry())
        self.animation.setEndValue(self.geometry().adjusted(-2, -2, 2, 2))
        self.animation.start()

class MainWindow(QMainWindow):
    """Janela principal da aplicação"""
    def __init__(self):
        super().__init__()
        self.setWindowTitle("Tornado ESP System")
        self.setGeometry(100, 100, 1200, 800)
        
        # Configura estilo global
        self.setStyleSheet("""
            QMainWindow {
                background-color: #0f0f1a;
            }
            QGroupBox {
                font-weight: bold;
                border: 2px solid #2c3e50;
                border-radius: 8px;
                margin-top: 10px;
                padding-top: 10px;
                color: #ecf0f1;
            }
            QGroupBox::title {
                subcontrol-origin: margin;
                left: 10px;
                padding: 0 5px 0 5px;
            }
            QLabel {
                color: #ecf0f1;
                font-size: 12px;
            }
        """)
        
        # Widget central
        central_widget = QWidget()
        self.setCentralWidget(central_widget)
        
        # Layout principal
        main_layout = QHBoxLayout()
        central_widget.setLayout(main_layout)
        
        # Widget de visualização do tornado
        self.tornado_widget = TornadoWidget()
        main_layout.addWidget(self.tornado_widget, 3)
        
        # Painel de controle
        control_panel = QWidget()
        control_panel.setFixedWidth(280)
        control_panel.setStyleSheet("background-color: #1e1e2e; border-radius: 10px; margin: 10px;")
        control_layout = QVBoxLayout()
        control_panel.setLayout(control_layout)
        
        # Título
        title_label = QLabel("🎯 Tornado ESP System")
        title_label.setStyleSheet("font-size: 20px; font-weight: bold; padding: 10px;")
        title_label.setAlignment(Qt.AlignCenter)
        control_layout.addWidget(title_label)
        
        # Grupo do botão principal
        button_group = QGroupBox("Controle Principal")
        button_layout = QVBoxLayout()
        
        # Botão principal com animação
        self.esp_button = ModernButton("🔴 DESATIVAR ESP")
        self.esp_button.clicked.connect(self.toggle_esp)
        button_layout.addWidget(self.esp_button)
        
        button_group.setLayout(button_layout)
        control_layout.addWidget(button_group)
        
        # Grupo de informações
        info_group = QGroupBox("Informações do Sistema")
        info_layout = QGridLayout()
        
        self.status_label = QLabel("Status: ATIVO")
        self.status_label.setStyleSheet("color: #4CAF50; font-weight: bold;")
        info_layout.addWidget(QLabel("ESP Status:"), 0, 0)
        info_layout.addWidget(self.status_label, 0, 1)
        
        self.mode_label = QLabel("Modo: Visualização Avançada")
        info_layout.addWidget(QLabel("Modo:"), 1, 0)
        info_layout.addWidget(self.mode_label, 1, 1)
        
        info_group.setLayout(info_layout)
        control_layout.addWidget(info_group)
        
        # Grupo de controle de rastreamento
        tracking_group = QGroupBox("Rastreamento")
        tracking_layout = QVBoxLayout()
        
        self.tracking_label = QLabel("🎯 Movendo o mouse sobre a área\npara ver a distância até o tornado")
        self.tracking_label.setAlignment(Qt.AlignCenter)
        self.tracking_label.setWordWrap(True)
        tracking_layout.addWidget(self.tracking_label)
        
        tracking_group.setLayout(tracking_layout)
        control_layout.addWidget(tracking_group)
        
        # Grupo de instruções
        instructions_group = QGroupBox("Instruções")
        instructions_layout = QVBoxLayout()
        
        instructions = [
            "• Botão principal: Ativa/Desativa ESP",
            "• ESP Ativo: Mostra contorno verde",
            "• Exibe distância do cursor",
            "• Mostra trajetória do tornado",
            "• Cursor com mira para referência"
        ]
        
        for instruction in instructions:
            label = QLabel(instruction)
            label.setStyleSheet("color: #bdc3c7; font-size: 11px;")
            instructions_layout.addWidget(label)
            
        instructions_group.setLayout(instructions_layout)
        control_layout.addWidget(instructions_group)
        
        # Espaçador
        control_layout.addStretch()
        
        # Adiciona painel de controle
        main_layout.addWidget(control_panel)
        
        # Configura rastreamento de mouse
        self.tornado_widget.setMouseTracking(True)
        self.tornado_widget.mouseMoveEvent = self.on_mouse_move
        
    def toggle_esp(self):
        """Alterna o estado do ESP"""
        if self.tornado_widget.esp_enabled:
            self.tornado_widget.esp_enabled = False
            self.esp_button.setText("🟢 ATIVAR ESP")
            self.esp_button.setStyleSheet("""
                QPushButton {
                    background-color: qlineargradient(x1: 0, y1: 0, x2: 0, y2: 1,
                                                      stop: 0 #f44336, stop: 1 #d32f2f);
                    border: none;
                    color: white;
                    padding: 12px 24px;
                    font-size: 16px;
                    font-weight: bold;
                    border-radius: 8px;
                    min-width: 150px;
                }
                QPushButton:hover {
                    background-color: qlineargradient(x1: 0, y1: 0, x2: 0, y2: 1,
                                                      stop: 0 #d32f2f, stop: 1 #c62828);
                }
            """)
            self.status_label.setText("Status: DESATIVADO")
            self.status_label.setStyleSheet("color: #f44336; font-weight: bold;")
        else:
            self.tornado_widget.esp_enabled = True
            self.esp_button.setText("🔴 DESATIVAR ESP")
            self.esp_button.setStyleSheet("""
                QPushButton {
                    background-color: qlineargradient(x1: 0, y1: 0, x2: 0, y2: 1,
                                                      stop: 0 #4CAF50, stop: 1 #45a049);
                    border: none;
                    color: white;
                    padding: 12px 24px;
                    font-size: 16px;
                    font-weight: bold;
                    border-radius: 8px;
                    min-width: 150px;
                }
                QPushButton:hover {
                    background-color: qlineargradient(x1: 0, y1: 0, x2: 0, y2: 1,
                                                      stop: 0 #45a049, stop: 1 #3d8b40);
                }
            """)
            self.status_label.setText("Status: ATIVO")
            self.status_label.setStyleSheet("color: #4CAF50; font-weight: bold;")
        
        self.tornado_widget.update()
        
    def on_mouse_move(self, event):
        """Atualiza a posição do mouse no widget do tornado"""
        self.tornado_widget.set_mouse_position(event.x(), event.y())
        
def main():
    """Função principal"""
    app = QApplication(sys.argv)
    app.setStyle('Fusion')
    
    window = MainWindow()
    window.show()
    
    sys.exit(app.exec_())

if __name__ == "__main__":
    main()

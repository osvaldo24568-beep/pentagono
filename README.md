from abc import ABC, abstractmethod

class Figura(ABC):
    @abstractmethod
    def calcular_perimetro(self) -> float:
        pass

    @abstractmethod
    def calcular_area(self) -> float:
        pass

    @abstractmethod
    def obtener_nombre(self) -> str:
        pass

class PentagonoRegular(Figura):
    def __init__(self, lado: float, apotema: float):
        self.lado = lado
        self.apotema = apotema

    def calcular_perimetro(self) -> float:
        return 5 * self.lado

    def calcular_area(self) -> float:
        return (self.calcular_perimetro() * self.apotema) / 2

    def obtener_nombre(self) -> str:
        return "Pentágono"

if __name__ == "__main__":
    p = PentagonoRegular(6, 4.1)
    print(p.obtener_nombre())
    print(f"Perímetro: {p.calcular_perimetro():.2f}")
    print(f"Área: {p.calcular_area():.2f}")

# Tabela de Responsividades Para Referência

---

## 📱 Celulares (iOS e Android)

### iOS (em **points**)
| Modelo              | Resolução lógica (points) | Escala (pixel ratio) | Resolução física (pixels) |
|---------------------|----------------------------|-----------------------|----------------------------|
| iPhone SE (2022)    | 375 × 667                  | 2×                   | 750 × 1334                 |
| iPhone 12 / 13 / 14 | 390 × 844                  | 3×                   | 1170 × 2532                |
| iPhone 14 Pro       | 390 × 844                  | 3×                   | 1179 × 2556                |
| iPhone 14 Pro Max   | 430 × 932                  | 3×                   | 1290 × 2796                |
| iPhone 15 Pro       | 393 × 852                  | 3×                   | 1179 × 2556                |
| iPhone 15 Pro Max   | 430 × 932                  | 3×                   | 1290 × 2796                |

### Android (em **dp**)
Android usa **dp (density-independent pixels)**, equivalente a points.  
Valores típicos de largura lógica:
| Categoria           | Largura lógica (dp) | Altura lógica (dp) | Resolução física comum |
|---------------------|----------------------|--------------------|-------------------------|
| HD (720p)           | ~360                 | ~640               | 1280 × 720              |
| Full HD (1080p)     | ~360–412             | ~740–846           | 1920 × 1080             |
| Quad HD (1440p)     | ~412                 | ~846               | 2560 × 1440             |
| 4K UHD              | ~480                 | ~960               | 3840 × 2160             |

---

## 💻 Notebooks

Notebooks não usam points/dp, mas **pixels físicos** com escalonamento de DPI.  
| Categoria           | Resolução física (pixels) | Nome comercial | Uso típico |
|---------------------|----------------------------|----------------|------------|
| Básico              | 1366 × 768                 | HD             | Entrada, baixo custo |
| Padrão              | 1920 × 1080                | Full HD        | Trabalho e estudo |
| Premium             | 2560 × 1440                | QHD / 2K       | Gamers, profissionais |
| Topo                | 3840 × 2160                | 4K UHD         | Design, edição de vídeo |

---

## 🖥️ Monitores

Monitores seguem a mesma lógica dos notebooks, mas com mais variedade:  
| Categoria           | Resolução física (pixels) | Nome comercial | Uso típico |
|---------------------|----------------------------|----------------|------------|
| Básico              | 1280 × 1024                | SXGA           | Escritório antigo |
| Padrão              | 1920 × 1080                | Full HD        | Mais comum hoje |
| Avançado            | 2560 × 1440                | QHD / 2K       | Gamers, criadores |
| Profissional        | 3840 × 2160                | 4K UHD         | Design, vídeo |
| Ultra-wide          | 3440 × 1440                | UWQHD          | Multitarefa, produtividade |
| Topo                | 5120 × 2880                | 5K             | Edição profissional |
| Futuro              | 7680 × 4320                | 8K UHD         | Alta definição extrema |

---

## 📌 Observações para Desenvolvedores
- **iOS:** sempre pense em **points**, não pixels. O sistema cuida da escala.  
- **Android:** use **dp** para layouts responsivos. O sistema adapta para densidades diferentes.  
- **Notebooks/Monitores:** aqui o foco é em **pixels físicos + DPI scaling** (Windows/macOS).  
- **Design responsivo:** sempre projete para **larguras lógicas** (375–430 points/dp em celulares).  

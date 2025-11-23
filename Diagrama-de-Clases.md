```mermaid
classDiagram

    %% NÚCLEO - GRAFO Y NODOS
    class Grafo {
        -Dictionary~int, PersonNode~ people
        +IEnumerable~PersonNode~ PeopleRedOnly
        +Add(name, coords, birthdate, age, bitmap, id, imagePath) void
        +Get(id) PersonNode
        +Remove(id) bool
        +LinkParentChild(parent, child, onlyTwoParents) bool
        +LinkPartners(a, b) bool
        -DetectionCycle(parent, child) bool
    }

    class PersonNode {
        -int id
        +string fullName
        +string coords
        +DateTime birthDate
        +int age
        +BitmapImage bitMap
        +string ImagePath
        +List~PersonNode~ Parents
        +List~PersonNode~ Children
        +HashSet~PersonNode~ Partners
        +Informacion() void
    }

    %% PERSISTENCIA - DTOs
    class PersonDto {
        +int Id
        +string FullName
        +string Coords
        +DateTime BirthDate
        +int Age
        +string ImagePath
        +List~int~ ParentsIds
        +List~int~ ChildrenIds
        +List~int~ PartnersIds
    }

    class FamilyDto {
        +List~PersonDto~ People
    }

    %% PERSISTENCIA - SERVICIOS
    class FamilyJsonRepository {
        -string FilePath
        +LoadFamily() Grafo
        +SaveFamily(grafo) void
    }

    class GraphMapper {
        +ToDto(grafo) FamilyDto
        +FromDto(familyDto) Grafo
    }

    %% APLICACIÓN PRINCIPAL
    class App {
        +Grafo Family
        +OnStartup(e) void
        +OnExit(e) void
    }

    class MainWindow {
        +Grafo Family
        +MainWindow()
        -sidebar_SelectionChanged(sender, e) void
        -Imagen_Click(sender, e) void
    }

    %% UTILIDADES
    class MapBounds {
        +MinX double
        +MaxX double
        +MinY double
        +MaxY double
    }

    class NavButton {
        +Uri NavLink
        +ImageSource Icon
        +NavLinkProperty DependencyProperty
        +IconProperty DependencyProperty
    }

    %% PÁGINA 1 - MAPA
    class Page1 {
        -PersonNode _selectedPerson
        -double _distancesFontSize
        +Page1()
        -Page1_Loaded(sender, e) void
        +SetDistancesFontSize(size) void
        -DistanceFontSizeSlider_ValueChanged(sender, e) void
        -DibujarMarcadores() void
        -TryGetCoords(person, x, y) bool
        -CrearMarcadorPersona(person, isSelected) UIElement
        -Marker_MouseLeftButtonUp(sender, e) void
        -DibujarLineas(origen) void
    }

    %% PÁGINA 2 - ÁRBOL GENEALÓGICO
    class Page2 {
        -Grafo _family
        -Canvas _treeCanvas
        -Dictionary~PersonNode, Point~ _nodePositions
        +Page2()
        +BtnAdd(sender, e) void
        -DibujarArbol() void
        +BuildLevelsConParejas(todasLasPersonas) Dictionary
        -CalcularPosicionesConParejas(niveles) void
        -DibujarTodasLasLineas() void
        +EncontrarParejaConHijosCompartidos(persona) PersonNode
        -DibujarLineaPareja(p1, p2) void
        -DibujarLineasPadreHijos(padre, pareja) void
        -DibujarTarjetas() void
        -CrearTarjetaPersona(p) Border
        +GenerarKey(p1, p2) string
    }

    %% PÁGINA 3 - ESTADÍSTICAS
    class Page3 {
        +Page3()
        -Page3_Loaded(sender, e) void
        -CalcularEstadisticas() void
        -TryGetCoords(person, x, y) bool
    }

    %% PÁGINA 4 - FORMULARIO NUEVA PERSONA
    class Page4 {
        -BitmapImage bitmapGlobal
        -string imagePathGlobal
        +Page4()
        -TextBox_TextChanged(sender, e) void
        -DropArea_DragEnter(sender, e) void
        -DropArea_DragOver(sender, e) void
        -DropArea_Drop(sender, e) void
        -NextPage(sender, e) void
    }

    %% PÁGINA 5 - ASIGNAR RELACIONES
    class Page5 {
        +Page5()
        -TextBox_TextChanged(sender, e) void
        -DropArea_DragEnter(sender, e) void
        -NextPage2(sender, e) void
        +FillCombo() void
    }

    %% PÁGINA 6 - LISTA DE PERSONAS
    class Page6 {
        +Page6()
        +RefreshGrafo() void
        +Eliminar(sender, e) void
        +BtnAdd(sender, e) void
        +BtnEditar(sender, e) void
    }

    %% RELACIONES DEL MODELO
    Grafo *-- PersonNode

    %% RELACIONES DE PERSISTENCIA
    FamilyDto *-- PersonDto
    FamilyJsonRepository ..> GraphMapper
    GraphMapper ..> Grafo
    GraphMapper ..> FamilyDto

    %% RELACIONES DE APLICACIÓN
    App *-- Grafo
    App ..> FamilyJsonRepository
    MainWindow ..> Grafo
    MainWindow ..> NavButton

    %% RELACIONES DE PÁGINAS CON GRAFO
    Page1 ..> Grafo
    Page2 ..> Grafo
    Page3 ..> Grafo
    Page4 ..> Grafo
    Page5 ..> Grafo
    Page6 ..> Grafo

    %% RELACIONES CON UTILIDADES
    Page1 ..> MapBounds
    Page3 ..> MapBounds
    Page4 ..> MapBounds
```
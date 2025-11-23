```mermaid
classDiagram

    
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

    
    class FamilyJsonRepository {
        -string FilePath
        +LoadFamily() Grafo
        +SaveFamily(grafo) void
    }

    class GraphMapper {
        +ToDto(grafo) FamilyDto
        +FromDto(familyDto) Grafo
    }

    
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

    
    class Page3 {
        +Page3()
        -Page3_Loaded(sender, e) void
        -CalcularEstadisticas() void
        -TryGetCoords(person, x, y) bool
    }

    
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

    
    class Page5 {
        +Page5()
        -TextBox_TextChanged(sender, e) void
        -DropArea_DragEnter(sender, e) void
        -NextPage2(sender, e) void
        +FillCombo() void
    }

    
    class Page6 {
        +Page6()
        +RefreshGrafo() void
        +Eliminar(sender, e) void
        +BtnAdd(sender, e) void
        +BtnEditar(sender, e) void
    }

    
    Grafo *-- PersonNode

    %% RELACIONES DE PERSISTENCIA
    FamilyDto *-- PersonDto
    FamilyJsonRepository ..> GraphMapper
    GraphMapper ..> Grafo
    GraphMapper ..> FamilyDto

    
    App *-- Grafo
    App ..> FamilyJsonRepository
    MainWindow ..> Grafo
    MainWindow ..> NavButton

    
    Page1 ..> Grafo
    Page2 ..> Grafo
    Page3 ..> Grafo
    Page4 ..> Grafo
    Page5 ..> Grafo
    Page6 ..> Grafo

    
    Page1 ..> MapBounds
    Page3 ..> MapBounds
    Page4 ..> MapBounds
```
# Navigation Example 1

## View 1
    @State private var activeLink: Bool = false
      
      var body: some View {
  
          NavigationView {
              NavigationLink("Show Second Screen", destination: SecondView(active: $activeLink), isActive: $activeLink)
              Text("This is screen 1")
          }
      }

## View 2 

    @Binding var active: Bool
      
    var body: some View {
          Button("back") {self.active = false}
          Text("This is screen 2")
    }

# why can a view use a return statement?

If a view is defined ad variable, it can be a read-only computed property.

In this case it is a variable, because it can change its balue if its dependencirs change their value, but it is computed, not set.
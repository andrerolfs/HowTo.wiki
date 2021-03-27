##### Table of Contents 

[Navigation Example 1](#navigation-example-1)

[Why can a view have a return statement?](#why-can-a-view-have-a-return-statement)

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

# Why can a view have a return statement?

If a view is defined as a variable, it can be a read-only computed property.

In this case it is a variable, because it can change its value if its dependencies change their value, but it is computed, not set.

Examples :

https://www.hackingwithswift.com/quick-start/swiftui/how-to-create-a-list-of-dynamic-items

# Introduction

First of all, this is not my code, all credits got to

[How to Create and Animate Checkboxes in SwiftUI](https://betterprogramming.pub/how-to-create-and-animate-checkboxes-in-swiftui-e428fe7cc9c1)

but I wanted to make this work for MacOS and to do this, you need to set a ButtonStyle.

I have found a solution here in GitHub, as well not by me : 

[Issue with Buttons in SwiftUI on MacOS](https://stackoverflow.com/questions/58419161/issue-with-buttons-in-swiftui-on-macos)

What you can see here is how I have combined the tutorial with the Button Style fix.

I mainly document it here so I can look it up when I need it.

# CheckBoxView Class

    import SwiftUI

    struct CheckBoxView: View {
        
        @Binding var checked : Bool
        @Binding var trimVal : CGFloat
        
        var animatableData: CGFloat {
            get { trimVal }
            set { trimVal = newValue }
        }
        
        var body: some View {
            ZStack {
                RoundedRectangle(cornerRadius:10)
                    .trim(from:0, to:trimVal)
                    .stroke(style: StrokeStyle(lineWidth:2))
                    .frame(width: 150, height: 150)
                    .foregroundColor(checked ? Color.green : Color.red)
                
                RoundedRectangle(cornerRadius:10)
                    .trim(from:0, to:1)
                    .frame(width: 120, height: 120)
                    .foregroundColor(checked ? Color.green : Color.blue)
                
                if checked {
                    Image(systemName: "checkmark")
                                .scaledToFit()
                }
            }
        }
    }

    struct CheckBoxView_Previews: PreviewProvider {
        static var previews: some View {
            CheckBoxView(checked: .constant(true), trimVal: .constant(1))
        }
    }

# ContentView Class

    import SwiftUI
    import CoreData

    struct ContentView: View {
        @Environment(\.managedObjectContext) private var viewContext

        @FetchRequest(
            sortDescriptors: [NSSortDescriptor(keyPath: \Item.timestamp, ascending: true)],
            animation: .default)
        
        private var items: FetchedResults<Item>

        @State var trimVal : CGFloat = 0
        @State var checked = false
        
        struct simpleButtonStyle: ButtonStyle {
            func makeBody(configuration: Self.Configuration) -> some View {
                configuration.label
            }
        }
        
        var body: some View {
            VStack {
                Button(action: {
                    if !self.checked {
                        withAnimation(Animation.easeIn(duration: 0.8)) {
                            self.trimVal = 1
                            self.checked.toggle()
                        }
                    } else {
                        withAnimation {
                            self.trimVal = 0
                            self.checked.toggle()
                        }
                    }
                }) {
                    CheckBoxView(checked : $checked, trimVal : $trimVal)
                }.buttonStyle(simpleButtonStyle())
            }
        }
    }

    struct ContentView_Previews: PreviewProvider {
        static var previews: some View {
            ContentView().environment(\.managedObjectContext, PersistenceController.preview.container.viewContext)
        }
    }


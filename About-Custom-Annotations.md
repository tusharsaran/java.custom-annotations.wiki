# Custom Annotations

Java Annotation is a tag that represents the metadata i.e. attached with class, interface, methods or fields to indicate some additional information which can be used by java compiler and JVM.

Annotations in Java are used to provide additional information, so it is an alternative option for XML and Java marker interfaces.

## Java Custom Annotations

Java Custom annotations or Java User-defined annotations are easy to create and use. The @interface element is used to declare an annotation.

Types of Annotation

There are three types of annotations.

Marker Annotation
Single-Value Annotation
Multi-Value Annotation
Here I have used all three custom annotations.

Built-In Java Annotations used in other annotations @Target @Retention @Inherited @Documented

@Target : @Target tag is used to specify at which type, the annotation is used.

The java.lang.annotation.ElementType enum declares many constants to specify the type of element where annotation is to be applied such as TYPE, METHOD, FIELD etc. Let's see the constants of ElementType enum:

Element Types	Where the annotation can be applied TYPE	class, interface or enumeration FIELD	fields METHOD	methods CONSTRUCTOR	constructors LOCAL_VARIABLE	local variables ANNOTATION_TYPE	annotation type PARAMETER	parameter

@Retention : @Retention annotation is used to specify to what level annotation will be available.

RetentionPolicy	Availability RetentionPolicy.SOURCE	refers to the source code, discarded during compilation. It will not be available in the compiled class. RetentionPolicy.CLASS	refers to the .class file, available to java compiler but not to JVM . It is included in the class file.

# Main
```java
import util.*;

import java.util.ArrayList;
import java.util.List;

public class Main {

    public static void main(String[] args) throws Exception {
        List<String> urls = Utils.loadUrlsFromFile("C:/Users/Usuario/Downloads/Nueva carpeta (3)/url.txt");

        List<Thread> workers = new ArrayList<>();
        List<UrlReader> readers = new ArrayList<>();

        for (String url : urls) {
            UrlReader reader = new UrlReader(url);
            Thread t = new Thread(reader);
            workers.add(t);
            readers.add(reader);
            t.start();
        }

        for (Thread t : workers) {
            t.join();
        }

        Utils.saveResultsToCsv("resultados_modificado.csv", readers);
        System.out.println("Archivo 'resultados_modificado.csv' generado con éxito.");
    }
}

```

# Utils
```java
package util;


import java.io.*;
import java.net.URI;
import java.util.*;

public class Utils {

    public static List<String> loadUrlsFromFile(String filepath) throws IOException {
        Set<String> urls = new LinkedHashSet<>(java.nio.file.Files.readAllLines(new File(filepath).toPath()));
        return new ArrayList<>(urls);
    }

    public static void saveResultsToCsv(String filepath, List<UrlReader> results) throws IOException {
        try (PrintWriter writer = new PrintWriter(filepath)) {
            writer.println("URL;LinksInternos");
            for (UrlReader reader : results) {
                writer.printf("%s;%d%n", reader.getUrl(), reader.getInternalLinksCount());
            }
        }
    }

    public static String extractDomain(String url) {
        try {
            URI uri = new URI(url);
            String host = uri.getHost();
            if (host == null) return "";
            return host.startsWith("www.") ? host.substring(4) : host;
        } catch (Exception e) {
            return "";
        }
    }
}
```

# UrlReader
```java
package util;
import java.io.*;
import java.net.*;
import java.util.*;
import java.util.regex.*;

public class UrlReader implements Runnable {

    private final String url;
    private int internalLinksCount = 0;

    public UrlReader(String url) {
        this.url = url;
    }

    @Override
    public void run() {
        try {
            String htmlContent = fetchHtmlContent(url);
            String domain = Utils.extractDomain(url);

            Set<String> uniqueInternalLinks = new HashSet<>();
            // Patrón alternativo para capturar href (más flexible)
            Pattern hrefPattern = Pattern.compile("href\\s*=\\s*['\"]([^'\"#>]+)['\"]", Pattern.CASE_INSENSITIVE);
            Matcher matcher = hrefPattern.matcher(htmlContent);

            while (matcher.find()) {
                String link = matcher.group(1);
                String absoluteLink = resolveLink(url, link);
                if (absoluteLink != null && absoluteLink.contains(domain)) {
                    uniqueInternalLinks.add(absoluteLink);
                }
            }

            internalLinksCount = uniqueInternalLinks.size();
            System.out.println("Procesado: " + url + " -> " + internalLinksCount + " links internos.");
        } catch (Exception e) {
            System.err.println("Error procesando URL " + url + ": " + e.getMessage());
            internalLinksCount = 0; // En caso de error, contar 0
        }
    }

    private String fetchHtmlContent(String urlStr) throws IOException {
        HttpURLConnection connection = (HttpURLConnection) new URL(urlStr).openConnection();
        connection.setRequestProperty("User-Agent", "Mozilla/5.0");
        connection.setConnectTimeout(7000);
        connection.setReadTimeout(7000);

        try (BufferedReader reader = new BufferedReader(
                new InputStreamReader(connection.getInputStream()))) {
            StringBuilder html = new StringBuilder();
            String line;
            while ((line = reader.readLine()) != null) {
                html.append(line);
            }
            return html.toString();
        }
    }

    private String resolveLink(String baseUrl, String link) {
        try {
            URI baseUri = new URI(baseUrl);
            URI resolvedUri = baseUri.resolve(link);
            return resolvedUri.toString();
        } catch (Exception e) {
            return null;
        }
    }

    public String getUrl() {
        return url;
    }

    public int getInternalLinksCount() {
        return internalLinksCount;
    }
}
```

# hilo virtual(unico cambio)
```java
for (String url : urls) {
    UrlReader reader = new UrlReader(url);
    Thread t = Thread.ofVirtual().unstarted(reader);  // hilo virtual
    workers.add(t);
    readers.add(reader);
    t.start();
}
```
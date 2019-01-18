* source

        package jp.samplesample.application.configuration;

        import org.apache.http.conn.ssl.X509HostnameVerifier;
        import org.springframework.beans.factory.annotation.Value;
        import org.springframework.context.annotation.Configuration;
        import org.springframework.context.annotation.Profile;
        import org.springframework.context.annotation.PropertySource;

        import javax.annotation.PostConstruct;
        import javax.net.ssl.HttpsURLConnection;
        import javax.net.ssl.SSLContext;
        import javax.net.ssl.SSLException;
        import javax.net.ssl.SSLSession;
        import javax.net.ssl.SSLSocket;
        import javax.net.ssl.TrustManager;
        import javax.net.ssl.X509TrustManager;

        import java.io.IOException;
        import java.net.Authenticator;
        import java.net.PasswordAuthentication;
        import java.security.KeyManagementException;
        import java.security.NoSuchAlgorithmException;
        import java.security.cert.CertificateException;
        import java.security.cert.X509Certificate;

        /**
        * local環境の時だけHTTP／HTTPSでプロキシーを通るようにしてHTTP接続先のSSL証明書チェックの無効化を設定します。
        */
        @Configuration
        @Profile("local")
        @PropertySource("classpath:proxy.properties")
        public class HttpProxyConfiguration {

            @Value("${proxy.host}")
            private String host;

            @Value("${proxy.port}")
            private String port;

            @Value("${proxy.user}")
            private String user;

            @Value("${proxy.password}")
            private String password;

            @PostConstruct
            private void setProxyAndDisableSSLValidation() {
                // Proxy for System
                System.setProperty("jdk.http.auth.tunneling.disabledSchemes", "");
                System.setProperty("jdk.http.auth.proxying.disabledSchemes", "");
                System.setProperty("http.proxyHost", host);
                System.setProperty("http.proxyPort", port);
                System.setProperty("https.proxyHost", host);
                System.setProperty("https.proxyPort", port);
                Authenticator.setDefault(new Authenticator() {
                    @Override
                    protected PasswordAuthentication getPasswordAuthentication() {
                        return new PasswordAuthentication(user, password.toCharArray());
                    }
                });
                // SSL証明書チェックの無効化
                disableSSLValidation();
            }

            // local環境用のSSLContextとその初期化
            private SSLContext localSSLContext() {
                try {
                    final SSLContext sslContext = SSLContext.getInstance("TLS");
                    sslContext.init(null, new TrustManager[]{new X509TrustManager() {
                        @Override
                        public void checkClientTrusted(X509Certificate[] certs, String s) throws CertificateException {
                        }
                        @Override
                        public void checkServerTrusted(X509Certificate[] certs, String s) throws CertificateException {
                        }
                        @Override
                        public X509Certificate[] getAcceptedIssuers() {
                            return new X509Certificate[0];
                        }
                    }}, null);
                    return sslContext;
                } catch (NoSuchAlgorithmException | KeyManagementException e) {
                    throw new RuntimeException("sslContext init failed.", e);
                }
            }

            // local環境用のHostnameVerifier
            private X509HostnameVerifier localHostnameVerifier() {
                return new X509HostnameVerifier() {
                    @Override
                    public void verify(String hostname, SSLSocket ssl) throws IOException {
                    }
                    @Override
                    public void verify(String hostname, X509Certificate cert) throws SSLException {
                    }
                    @Override
                    public void verify(String hostname, String[] cns, String[] subjectAlts) throws SSLException {
                    }
                    @Override
                    public boolean verify(String hostname, SSLSession session) {
                        return true;
                    }
                };
            }

            // HTTPS接続先のSSL証明書チェックの無効化
            private void disableSSLValidation() {
                HttpsURLConnection.setDefaultSSLSocketFactory(localSSLContext().getSocketFactory());
                HttpsURLConnection.setDefaultHostnameVerifier(localHostnameVerifier());
            }

        }
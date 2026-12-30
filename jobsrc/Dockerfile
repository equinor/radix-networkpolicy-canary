FROM scratch
COPY --from=busybox:1.38-musl /bin/sleep /bin/sleep
USER 65534
ENTRYPOINT ["/bin/sleep"]
CMD ["0"]

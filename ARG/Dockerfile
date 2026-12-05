ARG version
FROM almalinux:${version:-9}
ARG course="docker" \
    trainer="sivakumar" \
    duration="10hrs"
ENV course=${course} \
    trainer=${trainer}
RUN echo "Course is: ${course}, Trainer is: ${trainer}, Version: ${version}"
CMD ["sleep", "200"]